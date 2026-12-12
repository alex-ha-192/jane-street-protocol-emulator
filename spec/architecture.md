# Protocol emulator: architecture

ICARUS entry for the Jane Street protocol emulator ASIC competition. Target: IHP CMOS5L via Tiny Tapeout, 8×4 tiles.

## Overview

The chip sits between a host and a set of external pins. Data from the host is encoded into protocol traffic on the pins, and traffic on the pins is decoded back into data for the host. Both directions pass through a programmable core, so new protocols are added by loading new programs, not by changing hardware.

Every stage boundary inside the chip is a bus interface, and every buffer decouples its neighbours. The cores are synchronous by default and expose AMBA bus interfaces; the exact AMBA variants are TBD at spec freeze. The asynchronous req/ack click-stage design in `async.md` is retained as an experiment, but it is not expected to be the final implementation. Nothing outside a core assumes the core internal style.

Clocks appear at the synchronous cores, which run from a chip clock by default, and wherever the chip meets something with its own time base: the host link, the flash port, the SRAM macros and the pins.

The chip is a **store-and-forward gateway**. It captures a frame off the wire, parses it into the host-link format (see `host-link-format.md`), and hands it to the host. The host — an RP2350 running firmware written once, against that format — decides the response and sends it back. The chip converts the reply into wire format and puts it on the wire with correct timing. A new protocol is a new chip program; the host firmware does not change.

## Diagram

```mermaid
flowchart LR
    HOST[["Host<br/>RP2350"]]
    HIB["Input buffer<br/>from host"]
    LOAD["Loader<br/>flash port"]
    HOB["Output buffer<br/>to host"]
    ENC["<b>Encoder</b><br/>core<br/>SRAM controller<br/>SRAM-E"]
    DEC["<b>Decoder</b><br/>core<br/>SRAM controller<br/>SRAM-D"]
    ACC["Acceleration blocks"]
    POB["Output buffer<br/>to pin side"]
    PIB["Input buffer<br/>from pin side"]
    PIF["Pin interface<br/>timed engines"]
    PINS[["Pins<br/>8 in, 8 out, 8 bidir"]]

    HOST -->|host link| HIB
    HIB ==>|AMBA| ENC
    ENC ==>|AMBA| POB
    POB --> PIF

    HOST -->|flash| LOAD
    LOAD -->|SRAM-E| ENC
    LOAD -->|SRAM-D| DEC
    LOAD -.->|config| PIF
    ENC ===|AMBA| ACC
    DEC ===|AMBA| ACC
    DEC -.->|"auto-ACK control"| PIF

    HOST ---|"◀ host link"| HOB
    HOB ===|"◀ AMBA"| DEC
    DEC ===|"◀ AMBA"| PIB
    PIB ---|"◀"| PIF

    PIF <--> PINS
```

Thick lines are AMBA buses. The top row is the transmit path and runs left to right. The bottom row is the receive path and runs right to left, marked ◀; it is drawn without arrowheads because Mermaid cannot draw a right-to-left arrow without breaking the layout. Dotted links are not data paths: pin-interface configuration written at load time and timing-critical auto-ACK control from the decoder.

## Data paths

**Transmit:** Host → input buffer (from host) → encoder → output buffer (to pin side) → pin interface → pins. The host supplies a response in the host-link format; the encoder's program turns it into a wire-format frame — framing, line code, bit stuffing, CRC via the acceleration blocks — and the pin interface serialises it at the programmed rate.

**Receive:** Pins → pin interface → input buffer (from pin side) → decoder → output buffer (to host) → host. The pin interface captures a wire frame; the decoder's program decodes the line code, checks the CRC, matches addresses, and emits a host-link frame.

**Programming:** Host → loader → SRAM controller → SRAM-E or SRAM-D, each written separately. The loader also writes the pin interface's timing and mode registers, so loading a protocol configures the cores and the wire engines together.

Every data path passes through a coder. Nothing goes from a buffer to the pins, or from the pins to the host, without an encoder or decoder in between.

## Frame model

Tokens between the coders and the pin interface are **frames of wire-ready bits** tagged with pin assignment. The pin interface is a timed serializer and capturer, not a protocol engine: the cores build complete frames ahead of time, and the engine meters them onto the wire at the protocol's rate. Frames are handed over whole, so no per-bit traffic crosses the core boundary; the buffers absorb the rate mismatch.

Line codes — NRZ, NRZI, bit stuffing, Manchester — live in the programs, not in the engines. The engines stay generic (shift register, divider, capture), so a new line code is a program, not new hardware. The only behaviours kept in the engines are the reactions that cannot be pre-computed, listed under Pin interface below.

## Blocks

**Host.** RP2350 on the Tiny Tapeout demo board. Owns protocol semantics: receives host-link frames and events, decides the response, sends it back, and loads programs. Its firmware is written against the host-link format and does not change when protocols are added.

**Host-side buffers.** An input buffer holding data from the host and an output buffer holding data for the host. Both carry host-link frames wrapped in host-link transport framing (see `host-link-format.md`). They are the synchronisation boundary between the host's timing and the chip side: a host-timed port on one side, an AMBA port on the other.

**Loader.** Flash port from the host to the two program memories and the pin interface configuration. Writes SRAM-E and SRAM-D independently, and writes the pin interface's timing and mode registers as part of loading a protocol.

**Encoder.** A core, an SRAM controller and SRAM-E. The core runs its program from SRAM-E, translating host-link frames from the host-side input buffer into wire-format frames for the pin-side output buffer.

**Decoder.** A core, an SRAM controller and SRAM-D. The core runs its program from SRAM-D, parsing captured wire frames from the pin-side input buffer into host-link frames for the host-side output buffer. While a frame is still streaming it makes the link-layer decisions that must beat the host round trip — CRC check, address match — and hands the resulting status bits to the pin interface in time for the ACK slot.

**SRAM controller.** One per coder. Wraps the SRAM macro in an AMBA interface, so the core can fetch from it and the loader can write to it through the same bus. The loader writes only while the core is held in reset, so the two never compete: the controller contains a mux, not an arbiter.

**Acceleration blocks.** Shared hardware for common operations such as checksums and CRCs. Preferred: pin each block to one core — generation to the encoder, checking to the decoder — so no arbitration is needed. Either way, accelerator calls use the AMBA bus.

**Pin-side buffers.** An output buffer holding wire-format frames on their way to the pins and an input buffer holding captured frames from the pins. Frames are handed over whole; the decoder can start relaying a frame to the host before it has fully arrived. Raw capture (sniffer mode) is the sizing case.

**Pin interface.** Timed engines towards the pads plus a configuration bank: per timing channel, enable, mode, divisor, sample phase, open-drain enables and pin assignment; two or three independent channels so several protocols can run at once. The engines are generic serializers and capturers with no protocol semantics. The reactions that cannot be pre-computed are fixed engine modes:

- **Auto-ACK on decoder status.** Assert the I2C address ACK or the CAN ACK slot only when the decoder's link-status bits say the frame is good — a decision the host is structurally too late to make.
- **Stretch-until-token.** As I2C slave, hold SCL low until the next byte arrives through the whole chain, turning the host round trip into an elastic deadline.
- **Background events.** For example auto-SOF keep-alive in USB host mode.
- **Abort-on-readback.** Compare the bus at the sample point; if it disagrees with what is being sent (CAN-style arbitration), kill the shift and hand over to the capture side.

**Pins.** 8 inputs, 8 outputs and 8 bidirectional pins.

## Buses

**AMBA buses** at every internal boundary. The exact AMBA variants are TBD at spec freeze; the asynchronous req/ack click-stage experiment is confined to `async.md`:

| Bus | Traffic |
|---|---|
| Input buffer (from host) ⇄ encoder | Host-link frames from the host |
| Encoder ⇄ output buffer (to pin side) | Wire-format frames for the pins |
| Input buffer (from pin side) ⇄ decoder | Captured wire frames |
| Decoder ⇄ output buffer (to host) | Host-link frames for the host |
| Core ⇄ SRAM controller | Instruction fetches |
| Loader ⇄ SRAM controller | Program writes, quiescent at run time |
| Coder ⇄ acceleration blocks | AMBA call/response; exact variant TBD at spec freeze |

The decoder → pin-interface auto-ACK control path is not an AMBA bus: it is a small set of timing-critical control bits that tell the engines whether to ACK, NAK or abort, and it has to beat the ACK-slot deadline (see Deadline ownership).

**Timed buses** (externally timed, synchronisers at each crossing):

| Bus | Timing | Traffic |
|---|---|---|
| Host ⇄ host-side buffers | Host-timed | Host-link frames and events, both directions, in transport framing |
| Host → loader | Host-timed flash protocol | Program images for SRAM-E and SRAM-D, and pin-interface configuration |
| SRAM controller ↔ SRAM macro | Timed SRAM cycles | Instruction fetch reads at run time; program writes at load time; never both at once |
| Pin-side buffers ⇄ pin engines | Protocol timing | Wire frames serialised at the wire rate; samples captured at the sample points |

## Deadline ownership

The gateway works because every wire obligation is owned by a tier fast enough to meet it:

| Deadline scale | Owner | Examples |
|---|---|---|
| Bit time, ~0.1–1 µs | Pin engines | Auto-ACK, abort-on-readback, stretching |
| Bit time to host round trip, ~10–100 µs | Core programs (link layer) | CRC check → auto-ACK control, address match, framing |
| Slower than the round trip | Host MCU (semantics) | What frame to send, protocol state |

Per protocol: UART works in any role; SPI works as master and preload-only as slave; I2C works in any role given on-chip address match and stretch-until-token; CAN works as a node given on-chip CRC→auto-ACK; a 10BASE-T station works, as there is no link-level reply deadline; USB works as host or sniffer, but device mode cannot answer within turnaround, so it is out of scope.

## Handshaking

Blocks pass data over AMBA buses. The cores are synchronous and drive or accept the chosen AMBA interfaces; each buffer decouples the stages on either side of it, so a slow stage stalls only its neighbours. The exact AMBA variants are TBD at spec freeze. The async req/ack variant in `async.md` is not the default.

The SRAM macros are not AMBA parts, so each coder reaches its SRAM through an SRAM controller that turns an AMBA access into a timed SRAM access and completes the transfer when the data is ready.

The cores are clocked by default, and the core side of the chip also meets externally timed logic at the host interface and at the pin interface. Both crossings need synchronisation at the boundary. The full bus list is above.

## Instruction sets

One shared ISA. Both cores are format converters working in opposite directions: field extraction, byte and bitfield insert and extract, variable-length buffer moves, table lookups for headers, conditional dispatch on parsed fields, and calls to the acceleration blocks. General arithmetic is not the workload.

## Protocol scope

- **Commit:** UART, SPI and I2C — master for all three, I2C slave via the engine hooks.
- **Feasible with the frame model:** CAN (external transceiver on the demo board), USB low-speed host and sniffer.
- **Stretch:** 10BASE-T. Oversampling a Manchester stream at 40 MHz is digital, but the line levels want board magnetics.
- **Out:** live-response USB device mode, and anything at wire speed beyond 10BASE-T.

The host-link format is agreed at spec freeze; see `host-link-format.md`.

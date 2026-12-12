# Protocol emulator: architecture

ICARUS entry for the Jane Street protocol emulator ASIC competition. Target: IHP CMOS5L via Tiny Tapeout, 8×4 tiles.

## Overview

The chip sits between a host and a set of external pins. Data from the host is encoded into protocol traffic on the pins, and traffic on the pins is decoded back into data for the host. Both directions pass through a programmable core, so new protocols are added by loading new programs, not by changing hardware.

Most processing is asynchronous, in the style of AMULET: stages pass data with request/acknowledge handshakes rather than a shared clock.

## Diagram

```mermaid
flowchart LR
    HOST[["Host<br/>RP2350"]]
    HIB["Input buffer<br/>from host"]
    LOAD["Loader<br/>flash port"]
    HOB["Output buffer<br/>to host"]
    ENC["<b>Encoder</b><br/>async core<br/>SRAM req/ack controller<br/>SRAM-E"]
    DEC["<b>Decoder</b><br/>async core<br/>SRAM req/ack controller<br/>SRAM-D"]
    ACC["Acceleration blocks"]
    POB["Output buffer<br/>to pin side"]
    PIB["Input buffer<br/>from pin side"]
    PIF["Pin interface<br/>state machine"]
    PINS[["Pins<br/>8 in, 8 out, 8 bidir"]]

    HOST -->|host link format| HIB
    HIB ==>|req/ack| ENC
    ENC ==>|req/ack| POB
    POB --> PIF

    HOST -->|flash| LOAD
    LOAD -->|SRAM-E| ENC
    LOAD -->|SRAM-D| DEC
    ENC <-.-> ACC
    DEC <-.-> ACC

    HOST ---|"◀ host link format"| HOB
    HOB ===|"◀ req/ack"| DEC
    DEC ===|"◀ req/ack"| PIB
    PIB ---|"◀"| PIF

    PIF <--> PINS
```

Thick lines are req/ack buses. The top row is the transmit path and runs left to right. The bottom row is the receive path and runs right to left, marked ◀; it is drawn without arrowheads because Mermaid cannot draw a right-to-left arrow without breaking the layout. Dotted links connect the cores to the shared acceleration blocks.

## Data paths

**Transmit:** Host → input buffer (from host) → encoder → output buffer (to pin side) → pin interface → pins.

**Receive:** Pins → pin interface → input buffer (from pin side) → decoder → output buffer (to host) → host.

**Programming:** Host → loader → SRAM req/ack controller → SRAM-E or SRAM-D, each written separately.

Every data path passes through a coder. Nothing goes from a buffer to the pins, or from the pins to the host, without an encoder or decoder in between.

## Blocks

**Host.** RP2350 on the Tiny Tapeout demo board. Sends raw data, receives decoded data, and loads programs.

**Host-side buffers.** An input buffer holding data from the host and an output buffer holding data for the host. Both carry data in the host link format, the format for moving raw data between the host and the chip.

**Loader.** Flash port from the host to the two program memories. Writes SRAM-E and SRAM-D independently.

**Encoder.** An asynchronous core, an SRAM req/ack controller and SRAM-E. The core runs its program from SRAM-E, taking host data from the host-side input buffer and producing protocol output for the pin-side output buffer.

**Decoder.** An asynchronous core, an SRAM req/ack controller and SRAM-D. The core runs its program from SRAM-D, taking sampled input from the pin-side input buffer and producing host data for the host-side output buffer.

**SRAM req/ack controller.** One per coder. Wraps the SRAM macro in a request/acknowledge interface, so the asynchronous core can fetch from it and the loader can write to it through the same handshake. It also arbitrates between the two when the loader is active.

**Acceleration blocks.** Shared hardware for common operations such as checksumming, used by both cores.

**Pin-side buffers.** An output buffer holding encoded output on its way to the pins and an input buffer holding sampled input from the pins.

**Pin interface.** A separate state machine between the pin-side buffers and the pads. Handles both directions, including the bidirectional pins.

**Pins.** 8 inputs, 8 outputs and 8 bidirectional pins.

## Handshaking

Blocks pass data with request/acknowledge handshakes. A sender raises request when data is valid. The receiver raises acknowledge once it has taken the data. Each buffer decouples the stages on either side of it, so a slow stage stalls only its neighbours.

The SRAM macros are not handshaking parts, so each coder reaches its SRAM through an SRAM req/ack controller that turns a request into a timed SRAM access and acknowledges when the data is ready.

The asynchronous domain also meets clocked or externally timed logic at the host interface and at the pin interface. Both need synchronisation at the boundary.

## Instruction sets

The encoder and decoder may use separate instruction sets, each suited to its direction. Whether they share one is not yet fixed. Each ISA covers moving data through its buffers, operating on pins via the pin-side buffers, and calling the acceleration blocks.

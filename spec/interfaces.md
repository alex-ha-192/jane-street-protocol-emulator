# Interfaces

[`architecture.svg`](architecture.svg) is the canonical block diagram. This document
defines the external host interface, internal AMBA boundaries, buffering and
clock/reset rules, and the physical pin budget.

## Host interface

UART is the host transport. Three concerns stay distinct:

1. **Host transport bytes** move data across the host/chip boundary and handle clock
   domain crossing.
2. **Host packets** carry commands, stream data, completion status and events. Their
   framing/layout come from the profile's `host_packet_format`.
3. **Fixed manifest/Loader/bootstrap** is the host-visible format used to load, validate
   and activate a profile and discover its configured runtime packet format.

The Host MCU on the Tiny Tapeout demo board is the natural host, but any documented
host is acceptable. Exact UART pins, baud rate and optional flow control remain a
spec-freeze decision.

### Host packet format

Under model 1, the host packet format is supplied by the loaded
`host_packet_format` descriptor and interpreted by coder CPU software. UART and the
Host Incoming/Outgoing queues do not need protocol semantics to move bytes or packets.

Typical packet kinds, when a profile needs them, include profile load/activate,
transaction control, TX/RX data, events, completions, errors and raw capture.

### Fixed manifest/bootstrap

The host must always be able to parse one fixed manifest/bootstrap format. At minimum
it identifies the profile, gives integrity metadata, references both runtime
packet-format descriptors and drives Loader activation. It must let the host discover
`host_packet_format` and `pin_fifo_format` before the loaded profile becomes active.

### Timestamps

If timing is exposed, it must have explicit source, period/accuracy assumptions,
absolute/relative semantics, width/wrap rule and channel/edge identity in the relevant
`host_packet_format` or `pin_fifo_format` descriptor.

## Internal AMBA boundaries

AMBA is used at CPU, buffer, accelerator, mailbox and SRAM-controller boundaries. It is
deliberate, not a competition rule. `architecture.svg` labels the main AMBA stream
boundaries; a fuller boundary list is shown below.

| Boundary | Traffic |
|---|---|
| Host Outgoing ⇄ Encoder CPU | Profile-formatted host packets / queued stream data |
| Encoder CPU ⇄ TX FIFO | Protocol-program output entries and direction metadata |
| RX FIFO ⇄ Decoder CPU | Profile-configured captured entries, framing metadata and events |
| Decoder CPU ⇄ Host Incoming | Profile-formatted host packets / status and events |
| CPU ⇄ Flags/Mailbox | Transaction descriptors and completion records |
| CPU ⇄ SRAM controller | Instruction and constant/table reads |
| Loader ⇄ SRAM controller | Program and profile writes while the CPU is quiescent |
| Loader ⇄ packet-format/config targets | Host packet format and pin-FIFO format descriptors |
| CPU ⇄ generic accelerator | Configuration, stream input and results |

AMBA stream transfers need a contract independent of the chosen variant: beat width,
start/end/abort/channel tags, valid/ready, error/overflow signaling, ordering/correlation
and reset behaviour. The Loader/memory selection is a mux, not an arbiter.

### Fast decision path

The Decoder/Accelerator → Pin FSM path is not AMBA. It carries:

- decision valid/value;
- comparison result;
- CRC final/match status;
- readback mismatch;
- timeout;
- abort request.

Flags must include sequence/epoch information and known worst-case latency. A Pin FSM
must have a safe continuation when a flag is late, absent or stale. The
`Flags/Mailbox` block also contains the descriptor/completion mailbox, which uses
AMBA on the CPU side.

## Buffers and queue contracts

Queues exist to decouple rate-mismatched blocks. They do not make a missed wire
deadline correct. All queues are bounded and must define full/overflow/truncation
behaviour and stale-entry invalidation.

| Queue | Direction | Format | Notes |
|---|---|---|---|
| Host Incoming | Host ← Decoder | `host_packet_format` | Bridges MCU transport and chip; may cross clock domains |
| Host Outgoing | Host → Encoder | `host_packet_format` | Same, with defined priority/flow control for control packets |
| TX FIFO | Encoder → Pin FSM | `pin_fifo_format` | Underflow must invoke a defined routine continuation |
| RX FIFO | Pin FSM → Decoder | `pin_fifo_format` | External traffic cannot be back-pressured; overflow is reported/truncated |

Packet and entry formats are profile-defined. Fixed hardware supplies width/depth and
valid/ready/start/end/abort/overflow sideband. Payload/entry interpretation belongs to
coder CPU software or Pin FSM microcode under the loaded profile. Format changes only
take effect after quiescing and reloading/activating a profile.

Raw capture is an escape route for sniffing/debugging/unfamiliar line codes; it needs
bounded buffering or an explicit capture window and explicit drop/truncation indication.

### General queue rules

- Prefer one producer and one consumer.
- Preserve transaction correlation across queues.
- Never allow an unbounded stall in a path that owns a wire obligation.

## Clocks, reset and CDC

Prefer one chip clock with clock enables for programmable timing.

- Host and chip clock domains use async FIFOs or a defined request/ack scheme; never
  synchronise a multi-bit bus bit-by-bit.
- Single-bit control signals use synchronisers as appropriate; external pin inputs use
  the chosen synchronisation/oversampling rule before control decisions.
- Reset is synchronous in the chip domain, released through a synchroniser where
  required, and forces output enables to a safe state during reset, loading and profile
  changes.
- Profiles are volatile: after deselection/power loss, the host must reload and
  activate a profile.

CDC must be verified structurally and with randomised phase tests; gate-level
simulation alone is not proof of CDC correctness.

## Pin allocation

The device exposes 8 dedicated input pins, 8 dedicated output pins and 8 bidirectional
pins, with clock/reset outside the 24 user pins.

The final 24-pin allocation is open. It must account for:

- UART host transport, with optional flow control;
- profile loading through the fixed Loader/bootstrap path, including whether it reuses
  the UART transport or uses a separate physical mode;
- protocol input/output/bidirectional functions;
- optional external clock input;
- recovery and safe-state behaviour.

Functions may share pins only through a documented mode switch. The pin mux must never
allow two sources to drive one pad simultaneously, and profile or packet-format changes
occur only while the relevant blocks are quiescent.

Digital outputs and bidirectional pads do not include protocol-specific electrical
layers. Pull-ups, series resistors, transceivers, level shifting, magnetics and similar
components belong on a documented Pmod or external board circuitry.

## Spec-freeze items

The open, still-freeze decisions for this interface are tracked together with the
architecture freeze list in [`structure.md`](structure.md).


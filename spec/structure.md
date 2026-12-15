# Protocol emulator: structure

ICARUS entry for the Jane Street protocol emulator ASIC competition. The target is
IHP CMOS5L through Tiny Tapeout in an 8×4 tile allocation.

This document is the primary architecture specification. It defines the hardware
structure, the protocol-independent execution model and the competition constraints.
Exact instruction encodings, queue depths, bus variants, pin assignments and clock
frequency remain open until the spec-freeze decisions listed at the end.

## Design goal

The chip is a general-purpose protocol emulator. It connects a host MCU to digital
pads and converts between host packets and externally timed protocol traffic.

Protocol knowledge lives exclusively in loadable software:

- encoder and decoder programs;
- timed-engine microcode;
- accelerator configuration;
- pin and timing configuration;
- the host packet format descriptor;
- the pin-FIFO packet format descriptor.

The hardware does not contain UART, SPI, I²C, CAN, USB, Ethernet or other
protocol-specific blocks. Operations such as driving a pin, sampling a level,
counting ticks, shifting data, inserting an excerpt from a stream, computing a
configurable CRC or branching on a comparison are generic primitives from which
protocol implementations are built.

Packet formats are **software-defined by the loaded profile (model 1)**. Hardware
provides fixed transport/queue mechanics and generic primitives; the coder CPUs and
Pin FSMs interpret the profile's format descriptors.

A new protocol is added by loading a new profile, within the chip's documented
timing, memory and I/O envelope.

## Competition constraints

The [Jane Street competition brief](https://blog.janestreet.com/protocol-emulator-asic-competition/)
contains these hard requirements:

- Target IHP 130 nm CMOS5L using the Tiny Tapeout IHP Verilog template.
- Use at most an 8×4 tile allocation.
- Provide 8 inputs, 8 outputs and 8 bidirectional digital pins, plus clock and reset.
- Publish an open-source repository containing RTL, tests and a passing Tiny Tapeout
  GDS/precheck run.
- Document the architecture and instruction set.
- Provide an assembler or equivalent toolchain, with example programs.
- Document the verification approach and techniques used.
- Submit by **11:59pm AoE on 18 January 2027**.

The target shuttle is March 2027. The design uses the 1.2 V tile supply; the demo
board supplies 3.3 V I/O. There are no analogue pads, though documented external
pull-ups, transceivers, level shifters and similar circuitry may be used on a Pmod.

The brief gives approximately 1.0 mm² nominal tile area and roughly 1K logic cells
per tile as early estimation guidance. Those figures are not a precise synthesis
budget. Multiple SRAM macros are permitted, subject to area and Tiny Tapeout
precheck.

The brief states that the RP2350 demo-board clock has been confirmed usable at
60 MHz. It estimates about 10 ns round trip through pads and mux and an output
frequency of around 66 MHz, but notes that these are not silicon measurements.
The demo-board clock's absolute accuracy depends on its crystal; a dedicated
oscillator is appropriate where a protocol requires tight accuracy.

The competition explicitly permits architectures other than a conventional CPU,
including multiple engines sharing a pipeline. It prioritises reprogrammability,
architectural novelty, verification quality and the clarity of the write-up over
the raw count of demonstrated protocols.

## Architecture overview

![Protocol emulator architecture](architecture.svg)

The working architecture is heterogeneous:

- Host MCU and UART host transport;
- Host Incoming and Host Outgoing host queues;
- Loader for profile loading, validation and activation;
- synchronous Encoder and Decoder CPUs for protocol meaning and link-layer processing;
- generic Accelerators for repeated transformations;
- private SRAM-D and SRAM-E program memories;
- RX FIFO and TX FIFO pin-side stream queues;
- a combined Flags/Mailbox block for fast decision flags and descriptor/completion records;
- smaller programmable Pin FSMs for deterministic wire behaviour;
- a protocol-independent Pin MUX and Pads.

AMBA is a deliberate project choice for internal block interfaces, not a competition
requirement. `architecture.svg` labels the main AMBA stream boundaries; `interfaces.md`
lists the complete AMBA boundary set. The exact AMBA variants are selected at spec
freeze. Direct pin timing and the small fast-flag path are not AMBA buses.

### Diagram semantics

`architecture.svg` is the source of truth for block names and top-level data-flow
direction:

- block names in this document match `architecture.svg`;
- `AMBA` labels identify the main AMBA stream boundaries;
- the dashed path is profile loading from Host MCU through Loader to the SRAMs and
  configuration targets;
- fast flags are a non-AMBA bounded-latency path;
- `Flags/Mailbox` is one block providing two logical services;
- `Host Incoming` is host-centric (Decoder → host) and `Host Outgoing` is host-centric
  (host → Encoder);
- packet formats are profile-defined; the diagram shows queues and streams, not a fixed
  packet layout.

## Responsibilities

| Component | Owns | Must not own |
|---|---|---|
| Host MCU | Protocol policy, transaction-level decisions, profile selection and host packet parsing selected from the profile manifest | Individual wire transitions or fixed packet-format hardware |
| UART | Host transport bytes and host/chip clock crossing | Protocol or packet semantics |
| Host Incoming / Host Outgoing | Rate decoupling, ordering and correlation for host packets | Physical-wire back-pressure |
| Loader | Quiescing blocks, writing and validating profiles and format descriptors, atomic activation | Writes while a CPU or engine is executing |
| Encoder CPU | Host-packet interpretation, TX construction and link state | Deterministic per-bit timing through software loops |
| Decoder CPU | RX parsing, validation, host-packet generation and bounded decisions | An unbounded software dependency in a wire reaction |
| Accelerators | Generic repeated operations with known timing | Protocol or frame recognition |
| SRAM-D / SRAM-E | Private program and constant storage for their CPU | Shared arbitration in a timed path |
| RX FIFO / TX FIFO | Pin-side capture and transmit buffering in the configured entry format | Protocol state or frame interpretation |
| Flags/Mailbox | Fast decision flags; descriptor and completion records | Large payload storage |
| Pin FSMs | Precise driving, sampling, shifting, waiting, branching and abort | Large parsing jobs or protocol-specific recognition |
| Pin MUX | Routing, direction and safe reset state | Protocol state, line coding or frame interpretation |
| Pads | External digital interface and electrical boundary | Protocol or framing behaviour |

## Three meanings of “frame”

The word is used for three distinct concepts:

1. **Wire protocol frame** — a logical unit defined by the loaded protocol, such as
   a character, an SPI chip-select interval, an I²C transaction, a CAN frame or a
   USB packet. The protocol programs construct and recognise these units.
2. **Host packet** — a unit exchanged between a coder CPU and the host. Its format is
   the profile-configured `host_packet_format`; it is independent of the wire framing.
3. **Complete wire-ready internal frame** — the previous architecture's mandatory
   buffer of all encoded bits and pin assignments. It is now an optional optimisation,
   not the internal interface currency.

Removing the third item does not remove frames from protocols. It removes the rule
that a coder must finish and buffer a complete wire frame before a Pin FSM may
act.

## Data and control model

The internal currency is:

- profile-formatted host packets on Host Incoming and Host Outgoing;
- profile-formatted pin-FIFO entries on RX FIFO and TX FIFO;
- start, end, abort, channel and error metadata;
- transaction descriptors;
- completion and exception events;
- bounded fast decision flags.

The host packet format and pin-FIFO entry format are configured by the loaded profile
(model 1). Hardware provides fixed storage, valid/ready handshakes and minimum
start/end/abort/overflow sideband; coder CPUs and Pin FSM microcode interpret the
configured fields in software.

A descriptor selects a timed routine and supplies arguments such as channel, queue
identities, counts, timing parameters and a completion destination. It describes an
operation; it does not require a complete payload to be stored.

Protocol programs may still retain complete frames when needed, for example to retry
transmission, calculate a length or checksum before sending, or release data at a
scheduled time. That is a program decision.

### Transmit path

1. The host sends a profile-formatted packet through Host Outgoing.
2. The Encoder CPU consumes Host Outgoing through AMBA and interprets the configured
   `host_packet_format` under the loaded protocol program.
3. The Encoder constructs fields and data and configures generic Accelerators.
4. The Encoder writes TX FIFO entries in the configured `pin_fifo_format` and writes a
   descriptor into Flags/Mailbox.
5. A Pin FSM executes the selected routine, popping TX FIFO entries in the configured
   entry format and driving pins through Pin MUX.
6. The Engine samples readback and branches on input levels, timing events or fast
   status flags.
7. The Engine reports completion or an exception through Flags/Mailbox; the Encoder
   updates link state and sends a host packet through Host Incoming.

### Receive path

1. A Pin FSM drives the capture routine selected by the loaded profile.
2. Captured entries are pushed into RX FIFO in the configured `pin_fifo_format`.
3. The Decoder CPU consumes RX FIFO through AMBA and processes the stream incrementally.
4. Generic Accelerators may update CRC or comparison state as selected by the program.
5. The Decoder emits host packets through Host Incoming in the configured
   `host_packet_format` and, where timing permits, bounded decision flags through
   Flags/Mailbox.
6. The program reports frame completion, truncation, overflow or other events.

Receive processing need not wait for a complete wire frame. Transmit data need not
represent a complete frame ahead of time.

### Cooperation rules

- A fast decision must carry an epoch or sequence identifier.
- A Pin FSM must have a safe continuation when a decision is late or absent.
- A decoder result intended for a later transaction must never be consumed as current.
- The host must not be required to participate in a sub-wire-time decision.
- A packet format change requires quiescing and profile reload/activation; it is not a
  live runtime mutation.
- A protocol and rate are supported only when their worst-case path fits the
  documented timing envelope.

## Blocks

**Host MCU.** The RP2350 on the Tiny Tapeout demo board is the natural host. It owns
protocol policy, decides transactions, supplies data and loads profiles. A generic host
driver reads the profile manifest to select the configured host packet format; a
profile may still require host application logic.

**UART.** The UART is the host transport. It moves bytes and crosses clock domains; it
does not interpret the host packet format.

**Host Incoming and Host Outgoing.** These queues carry profile-formatted host packets
and events, bridge clock domains and decouple the host from CPU progress. `Host Outgoing`
feeds the Encoder; the Decoder feeds `Host Incoming`. They are described in
`interfaces.md`.

**Loader.** The Loader writes CPU program memories, timed-engine microcode, accelerator
configuration, pin/timing configuration and the packet-format descriptors. It operates
only while the affected blocks are held quiescent. It validates a profile and releases
its blocks atomically.

**Encoder CPU.** The Encoder runs the TX-side protocol program from SRAM-E. It consumes
Host Outgoing, interprets the configured host packet format, and emits TX FIFO
entries, descriptors, accelerator requests, completion records and fast status.

**Decoder CPU.** The Decoder runs the RX-side protocol program from SRAM-D. It consumes
RX FIFO entries in the configured pin-FIFO format, emits host packets through Host
Incoming, and supplies bounded decisions where the profile proves they meet the deadline.

**Pin FSMs.** Each engine runs deterministic microcode and has its own counters,
registers and microcode store or private memory. It owns pin drive/sample timing, the
configured FIFO entry interpretation and the immediate reaction policy in its loaded
program. It does not recognise a named protocol in hardware.

**Generic Accelerators.** These provide programmable CRC, comparison, packing, shifting,
timestamping and similar operations. A preferred implementation gives each CPU its own
accelerator instance to avoid arbitration. Accelerator accesses use AMBA; direct flag
outputs are generic status only.

**SRAM controllers and program memories.** Each CPU reaches its private program SRAM
through an SRAM controller that converts AMBA accesses into timed macro cycles. The
Loader writes the same macro while the CPU is stopped, so the controller selects between
two quiescent masters rather than arbitrating between them. Timed engines may have
separate microcode storage or a shared memory with a specified fixed access schedule;
unpredictable fetch contention is not acceptable in a timed path.

**RX FIFO and TX FIFO.** The TX FIFO holds outgoing entries in the configured
`pin_fifo_format`; the RX FIFO holds captured entries, events and timestamps in the same
profile-configured format family. Frames are not required to be handed across these
boundaries whole. The Decoder may relay or process data before reception finishes.

**Flags/Mailbox.** This block provides two logical services: non-AMBA fast decision
flags from the Decoder/Accelerators to the Pin FSMs, and the descriptor/completion
mailbox between the CPUs and the Pin FSMs. Fast flags carry decisions; the mailbox
carries records and events.

**Pin MUX.** The mux applies static or quiescently changed routing, direction and
output-enable configuration. It has no framing, line-code or protocol state. It forces
safe output values during reset and profile changes. It must prevent multiple drivers
from enabling onto one pad.

**Pads.** Eight inputs, eight outputs and eight bidirectional pins, plus clock and reset.
External electrical layers are documented separately.

## Internal buses

AMBA is the project's chosen interface family inside the CPU/buffer/SRAM/accelerator
subsystem. This is an engineering decision, not a competition rule. The exact AMBA
variants are fixed at spec freeze. The traffic and contracts are listed in
`interfaces.md`.

The following paths are deliberately not AMBA:

- pin-level drive, sample, readback and output-enable paths;
- timing ticks and waits;
- the small fast-decision flag path;
- asynchronous external inputs after their defined synchronisation.

This specification assumes synchronous CPUs and Pin FSMs. Asynchronous processor
alternatives are outside its normative scope.

## Deadline ownership

| Time scale | Owner | Typical obligation |
|---|---|---|
| Sub-bit to a few bit times | Pin FSMs and fast flags | Drive, sample, readback, timeout, bounded branch |
| Bit time through CPU processing interval | Encoder/decoder program | Parse, compare, checksum, prepare a bounded decision |
| Transaction and host-policy interval | Host MCU | What operation to request next and what protocol state means |
| Beyond buffering capacity | Error path | Abort, truncate, report overrun or drop |

Every profile must provide a timing envelope: selected clock, tick rate, worst-case
timed-engine cycles, CPU instruction budget, queue service bound, accelerator latency,
fast-flag latency and pad/mux contribution. A behaviour is supported only when the
complete path meets its protocol deadline.

The RP2350 demo-board clock has been confirmed usable at 60 MHz. This is a reference
point, not a frozen chip frequency. Standard target settings such as common UART baud
rates, SPI modes 0–3 and I²C at 100/400 kHz are demonstrations, not competition limits.

## Protocol scope

- **Baseline demonstrations:** UART, SPI and I²C.
- **Recommended settings:** common UART rates, SPI modes 0–3, I²C at 100 and 400 kHz.
- **Stretch demonstrations:** low-speed USB and 10 Mbit Ethernet.
- **Other possible protocols:** JTAG, SWD, PS/2 and CAN, subject to timing and external
  electrical requirements.
- **Optional advantages:** concurrent protocol channels and multiple controller/target
  roles, where implementation evidence supports them.

No protocol is assigned a dedicated hardware block. All roles and behaviors are loaded
programs. A protocol is claimed only after its programs, timing trace and verification
evidence exist.

## Profiles and operation

A profile contains the Encoder program, Decoder program, timed-engine microcode,
accelerator configuration, pin/timing configuration, the `host_packet_format`
descriptor, the `pin_fifo_format` descriptor, version metadata and an integrity check.
The Loader quiesces the relevant blocks, writes and validates the profile, then releases
the blocks together.

Packet formats are software-defined (model 1): the Loader writes format descriptors into
configuration memory and the coder CPUs and Pin FSM microcode interpret them. There is
no fixed hardware host packet layout or pin-FIFO entry layout.

Programs are volatile. Deselection or power loss erases them, so the host must reload
and activate a profile after the design is selected again. A partial or invalid profile
must not become active.

## Spec-freeze decisions

The following must be agreed before the architecture is frozen:

- `architecture.svg` accepted as the canonical top-level block diagram;
- final Encoder/Decoder CPU ISA and timed-engine ISA;
- AMBA variants for stream, control and memory paths;
- CPU and engine program-memory organisation, including SRAM macro selection;
- UART host transport, host packet format descriptor schema and physical pin allocation;
- fixed profile manifest, Loader/bootstrap protocol and activation rules;
- pin-FIFO format descriptor schema and fixed FIFO physical width/depth;
- model 1 software-defined format limits and Loader validation rules;
- clock frequency, timing-tick granularity and reset behavior;
- queue depths, overflow policy and timestamp format;
- generic accelerator set and CRC parameterisation;
- profile format, assembler/toolchain and reference simulator;
- worked timing traces for the baseline demonstrations;
- synthesis, SRAM integration and place-and-route evidence supporting the area budget.

## Reference

The competition rules, FAQ and judging criteria are published in the
[Jane Street protocol emulator announcement](https://blog.janestreet.com/protocol-emulator-asic-competition/).


# Protocol emulator: structure

ICARUS entry for the Jane Street protocol emulator ASIC competition. The target is
IHP CMOS5L through Tiny Tapeout in an 8×4 tile allocation.

This document is the primary architecture specification. It defines the hardware
structure, the protocol-independent execution model and the competition constraints.
Exact instruction encodings, queue depths, bus variants, pin assignments and clock
frequency remain open until the spec-freeze decisions listed at the end.

## Design goal

The chip is a general-purpose protocol emulator. It connects a host MCU to digital
pads and converts between host messages and externally timed protocol traffic.

Protocol knowledge lives exclusively in loadable software:

- encoder and decoder programs;
- timed-engine programs;
- accelerator configuration;
- pin and timing configuration.

The hardware does not contain UART, SPI, I²C, CAN, USB, Ethernet or other
protocol-specific blocks. Operations such as driving a pin, sampling a level,
counting ticks, shifting data, inserting an excerpt from a stream, computing a
configurable CRC or branching on a comparison are generic primitives from which
protocol implementations are built.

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

The working architecture is heterogeneous:

- larger synchronous encoder and decoder CPUs for protocol meaning and link-layer
  processing;
- smaller programmable timed engines for deterministic wire behaviour;
- generic accelerators for repeated transformations;
- queues and mailboxes to decouple independently progressing blocks;
- bounded fast flags for deadline-sensitive coordination;
- a protocol-independent pin mux.

AMBA is a deliberate project choice for internal block interfaces, not a competition
requirement. It provides familiar transfer semantics and modular verification. The
exact AMBA variants are selected at spec freeze. Direct pin timing and the small
fast-flag path are not AMBA buses.

```mermaid
flowchart LR
    MCU[["Host MCU<br/>RP2350 or documented host"]]
    LOAD["Loader"]
    HT["Host transport<br/>framing and clock crossing"]
    HIQ["Host input queue"]
    HOQ["Host output queue"]
    ENC["<b>Encoder CPU</b><br/>SRAM-E"]
    DEC["<b>Decoder CPU</b><br/>SRAM-D"]
    TXQ["TX stream FIFO"]
    RXQ["RX stream FIFO"]
    MAIL["Descriptor and completion<br/>mailboxes"]
    FSM["<b>Programmable timed FSMs</b><br/>microcode + counters"]
    ACC["Generic accelerators<br/>CRC, compare, pack, shift"]
    FLAGS["Fast decision flags"]
    MUX["Pin mux<br/>routing, direction, safe reset"]
    PINS[["Pads<br/>8 in, 8 out, 8 bidir"]]

    MCU <-->|host link| HT
    MCU -->|load profile| LOAD
    HT --> HIQ
    HIQ ==>|AMBA| ENC
    ENC ==> TXQ
    TXQ --> FSM
    FSM <-->|"drive / sample"| MUX
    MUX <--> PINS
    MUX --> RXQ
    RXQ ==>|AMBA| DEC
    DEC ==> HOQ
    HOQ --> HT
    HT -->|messages and events| MCU

    LOAD -.->|programs and config| ENC
    LOAD -.->|programs and config| DEC
    LOAD -.->|microcode and config| FSM

    ENC ===|AMBA| ACC
    DEC ===|AMBA| ACC
    DEC -->|bounded status| FLAGS
    ACC -->|generic results| FLAGS
    FLAGS -->|branch inputs| FSM

    ENC <-->|AMBA| MAIL
    DEC <-->|AMBA| MAIL
    FSM <-->|descriptors and events| MAIL
```

Thick lines are AMBA interfaces. Dotted lines are load-time configuration. The
fast-flag path is a small collection of timing-critical control signals, not an
AMBA bus.

## Responsibilities

| Component | Owns | Must not own |
|---|---|---|
| Host MCU | Protocol policy and transaction-level decisions | Individual wire transitions or host-link framing hardware |
| Encoder CPU | Host-message interpretation, TX construction and link state | Deterministic per-bit timing through software loops |
| Decoder CPU | RX parsing, validation, host-message generation and bounded decisions | An unbounded software dependency in a wire reaction |
| Timed engines | Precise driving, sampling, shifting, waiting, branching and abort | Large parsing jobs or protocol-specific recognition |
| Accelerators | Generic repeated operations with known timing | Protocol or frame recognition |
| Queues/mailboxes | Rate decoupling, ordering and completion | Physical-wire back-pressure |
| Pin mux | Routing, direction and safe reset state | Protocol state, line coding or frame interpretation |
| Loader | Writing and validating profiles while engines are stopped | Programme writes while a CPU or engine is executing |

## Three meanings of “frame”

The word is used for three distinct concepts:

1. **Wire protocol frame** — a logical unit defined by the loaded protocol, such as
   a character, an SPI chip-select interval, an I²C transaction, a CAN frame or a
   USB packet. The protocol programs construct and recognise these units.
2. **Host-link message** — a command, data item, completion or event exchanged with
   the MCU. It is independent of the wire framing.
3. **Complete wire-ready internal frame** — the previous architecture's mandatory
   buffer of all encoded bits and pin assignments. It is now an optional optimisation,
   not the internal interface currency.

Removing the third item does not remove frames from protocols. It removes the rule
that a coder must finish and buffer a complete wire frame before a timed engine may
act.

## Data and control model

The internal currency is:

- streams of data words or packed observations;
- start, end, abort, channel and error metadata;
- transaction descriptors;
- completion and exception events;
- bounded fast decision flags.

A descriptor selects a timed routine and supplies arguments such as channel, queue
identities, counts, timing parameters and a completion destination. It describes an
operation; it does not require a complete payload to be stored.

Protocol programs may still retain complete frames when needed, for example to retry
transmission, calculate a length or checksum before sending, or release data at a
scheduled time. That is a program decision.

### Transmit path

1. The host sends a command or TX data message.
2. The encoder CPU interprets it under the loaded protocol program.
3. The encoder constructs fields and data, and configures generic accelerators.
4. The encoder writes TX data into a stream FIFO and a descriptor into the mailbox.
5. A timed engine executes the selected routine, consuming data and driving pins.
6. The engine samples readback and branches on input levels, timing events or generic
   status flags.
7. The engine reports completion or an exception; the encoder updates link state and
   sends a host message.

### Receive path

1. A timed engine drives the capture routine selected by the loaded profile.
2. Captured words, observations, timestamps and framing events enter the RX queue.
3. The decoder CPU processes the stream incrementally.
4. Generic accelerators may update CRC or comparison state as selected by the program.
5. The decoder emits host-link messages and, where timing permits, bounded decision
   flags for the timed engines.
6. The program reports frame completion, truncation, overflow or other events.

Receive processing need not wait for a complete wire frame. Transmit data need not
represent a complete frame ahead of time.

### Cooperation rules

- A fast decision must carry an epoch or sequence identifier.
- A timed engine must have a safe continuation when a decision is late or absent.
- A decoder result intended for a later transaction must never be consumed as current.
- The host must not be required to participate in a sub-wire-time decision.
- A protocol and rate are supported only when their worst-case path fits the
  documented timing envelope.

## Blocks

**Host.** The RP2350 on the Tiny Tapeout demo board is the natural host. It owns
protocol policy, decides transactions, supplies data and loads profiles. Its transport
driver and common message handling can remain stable across protocol programs, though
new protocol policy may require new MCU application code.

**Host transport and queues.** These carry host messages and events, bridge clock
domains and decouple the host from CPU progress. They are described in `interfaces.md`.

**Loader.** The loader writes CPU program memories, timed-engine microcode, accelerator
configuration and pin/timing configuration. It operates only while the affected blocks
are held quiescent. It validates a profile and releases its blocks atomically.

**Encoder CPU.** The encoder runs the TX-side protocol program from SRAM-E. It consumes
host messages and emits stream data, descriptors, accelerator requests, completion
messages and fast status.

**Decoder CPU.** The decoder runs the RX-side protocol program from SRAM-D. It consumes
captured streams, emits host messages and events, and supplies bounded decisions where
the profile proves they meet the deadline.

**Timed engines.** Each engine runs deterministic microcode and has its own counters,
registers and microcode store or private memory. It owns pin drive/sample timing and
the immediate reaction policy in its loaded program. It does not recognise a named
protocol in hardware.

**Generic accelerators.** These provide programmable CRC, comparison, packing, shifting,
timestamping and similar operations. A preferred implementation gives each CPU its own
accelerator instance to avoid arbitration. Accelerator accesses use AMBA; direct flag
outputs are generic status only.

**SRAM controllers and program memories.** Each CPU reaches its private program SRAM
through an SRAM controller that converts AMBA accesses into timed macro cycles. The
loader writes the same macro while the CPU is stopped, so the controller selects between
two quiescent masters rather than arbitrating between them. Timed engines may have
separate microcode storage or a shared memory with a specified fixed access schedule;
unpredictable fetch contention is not acceptable in a timed path.

**Pin-side queues.** The TX queue holds outgoing data and descriptors; the RX queue
holds captured words, events and timestamps. Frames are not required to be handed across
these boundaries whole. The decoder may relay or process data before reception finishes.

**Pin mux.** The mux applies static or quiescently changed routing, direction and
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

This specification assumes synchronous CPUs and timed engines. Asynchronous processor
alternatives are outside its normative scope.

## Deadline ownership

| Time scale | Owner | Typical obligation |
|---|---|---|
| Sub-bit to a few bit times | Timed engine and generic fast flags | Drive, sample, readback, timeout, bounded branch |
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

A profile contains the encoder program, decoder program, timed-engine microcode,
accelerator configuration, pin/timing configuration, version metadata and an integrity
check. The loader quiesces the relevant blocks, writes and validates the profile, then
releases the blocks together.

Programs are volatile. Deselection or power loss erases them, so the host must reload
and activate a profile after the design is selected again. A partial or invalid profile
must not become active.

## Spec-freeze decisions

The following must be agreed before the architecture is frozen:

- final encoder/decoder CPU ISA and timed-engine ISA;
- AMBA variants for stream, control and memory paths;
- CPU and engine program-memory organisation, including SRAM macro selection;
- host transport, host message envelope and physical pin allocation;
- clock frequency, timing-tick granularity and reset behavior;
- queue depths, overflow policy and timestamp format;
- generic accelerator set and CRC parameterisation;
- profile format, assembler/toolchain and reference simulator;
- worked timing traces for the baseline demonstrations;
- synthesis, SRAM integration and place-and-route evidence supporting the area budget.

## Reference

The competition rules, FAQ and judging criteria are published in the
[Jane Street protocol emulator announcement](https://blog.janestreet.com/protocol-emulator-asic-competition/).


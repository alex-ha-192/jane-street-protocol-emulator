# Interfaces

This document defines the external host interface, the internal AMBA boundaries,
buffering and clock-crossing rules, and the physical pin budget.

## Host interface

### Layer separation

Two layers must remain distinct:

1. **Host transport framing** delimits bytes or messages on the physical link to
   the MCU. It concerns length, framing, flow control, link checking and recovery.
2. **Host-link messages** carry commands, stream data, completion status and events.

The transport is fixed by the project at spec freeze. It is not prescribed by the
competition. The RP2350 on the Tiny Tapeout demo board is the natural host, but any
documented host implementation is acceptable.

### Host-link messages

A common envelope allows the host transport and generic parsing to remain stable as
protocol payloads change. A conceptual message contains:

| Field | Purpose |
|---|---|
| Version / profile ID | Identifies the loaded profile and message-layout revision |
| Message class | Command, TX data, RX data, event, completion, error or raw capture |
| Channel | Identifies the timing channel or logical protocol instance |
| Correlation ID | Associates commands, data and completions with one transaction |
| Length | Bounds the payload and permits streaming |
| Flags | Direction, framing, truncation and other generic attributes |
| Payload | Generic bytes or protocol-defined fields |
| Status | Completion, validation, overflow, abort and error information |
| Timestamp | Optional coarse timing information with an explicit unit and wrap rule |

Field widths, byte order and the complete message-class list are open decisions.
Protocol programs define the interpretation of protocol-specific payloads. The host
transport should not need to know UART, SPI, I²C or future protocol semantics merely
to move messages.

Useful message classes include:

- load, validate and activate a profile;
- execute a protocol transaction;
- transmit data;
- receive data;
- report a protocol or bus event;
- report transaction completion;
- report errors and dropped data;
- deliver raw captured samples.

### Stability promise

The stable boundary is the host transport plus the common envelope and generic
delivery mechanisms. New protocol programs can reuse that boundary when their
payloads fit its generic facilities. New protocol *policy* on the MCU may still
require new application logic; it is not accurate to promise that every byte of MCU
firmware is unchanged forever.

### Raw capture

Raw capture is an escape route for sniffing, debugging and unfamiliar line codes.
The program forwards captured samples or packed observations, with timing and pin
metadata, for host-side parsing. Raw capture must have a bounded buffer policy and
an explicit drop indication. It cannot imply unbounded host bandwidth.

### Timestamps

Every timestamped observation must specify:

- tick source;
- tick period and accuracy assumptions;
- whether it is absolute or relative;
- width and wrap behavior;
- which channel and edge it belongs to.

The timestamp unit may not be left implicit in a protocol-specific “divider tick”,
because that would make the host format depend on each loaded profile.

## Internal AMBA interfaces

AMBA is retained deliberately as the internal block interface standard. It is not
required by the competition. The choice buys familiar burst, handshake and
verification conventions at CPU, buffer, accelerator and memory boundaries.

The exact variants are selected at spec freeze. Candidate functional roles, without
selecting the final AMBA family yet, are:

| Boundary | Traffic |
|---|---|
| Host input queue ⇄ encoder CPU | Host messages and queued stream data |
| Encoder CPU ⇄ TX stream buffer | Protocol-program output data and framing metadata |
| RX stream buffer ⇄ decoder CPU | Captured data, framing metadata and events |
| Decoder CPU ⇄ host output queue | Host-link messages, status and events |
| CPU ⇄ descriptor/completion mailbox | Transaction descriptors and completion records |
| CPU ⇄ SRAM controller | Instruction and constant/table reads |
| Loader ⇄ SRAM controller | Program and profile writes while the CPU is quiescent |
| CPU ⇄ generic accelerator | Configuration, stream input and results |

All AMBA stream transfers need a contract independent of the chosen variant:

- a word or beat width;
- start, end, abort and channel tags;
- valid/ready back-pressure rules;
- error and overflow signaling;
- ordering and correlation rules;
- reset behavior.

The loader/core memory selection is a mux, not an arbiter: loaders write only while
the relevant CPU and timed engines are stopped.

### Fast decision path

The decoder → timed-engine status path is not AMBA. It carries a small number of
generic flags such as:

- decision valid;
- decision value;
- comparison result;
- CRC final/match status;
- readback mismatch;
- timeout;
- abort request.

Flags must include a sequence or epoch tag so a stale result cannot affect a later
transaction. Their worst-case latency belongs in the timing budget for any loaded
profile that uses them.

## Buffers and queue contracts

Queues allow the CPUs, timed engines, host and accelerators to progress independently.
They do not make a missed wire deadline correct.

### Host-side queues

Host input and output queues bridge the MCU transport and the chip. They may cross
clock domains. They need:

- bounded capacity;
- lossless behavior while they have space;
- a defined policy when full;
- an event or status indication for dropped messages, truncation or overrun;
- separate priority or flow paths for short control messages if large payloads could
  delay a deadline-sensitive command.

### Pin-side transmit buffering

Each active transmit path needs at least a holding or shift register and preferably a
small elastic FIFO ahead of it. The timed engine can prepare future items while the
current item is being emitted. Underflow must invoke a defined routine continuation
rather than corrupting output timing.

### Pin-side receive buffering

External traffic cannot be back-pressured. Each receive channel needs capture or shift
storage and a FIFO between capture and the decoder. Its depth must cover the worst-case
decoder service interval plus alignment margin. Since input cannot be stopped, overflow
is reported and the affected data is marked truncated or dropped.

Raw capture needs either a larger bounded buffer or an explicit capture window. It
cannot be sized for arbitrary duration without a host-throughput calculation.

### General queue rules

- Prefer one producer and one consumer.
- Keep command, data and completion paths distinguishable.
- Specify reset behavior and stale-message invalidation.
- Preserve transaction correlation across queues.
- Define whether overflow discards oldest, newest or aborts the transaction.
- Never allow an unbounded stall in a path that owns a wire obligation.

## Clocks, reset and crossing rules

The preferred implementation uses one chip clock with clock enables for programmable
timing. An externally divided clock should not be required merely to generate protocol
timing.

- Host-clock and chip-clock domains use asynchronous FIFOs or a defined multi-bit
  request/ack scheme, not independent synchronisers on every data bit.
- Single control signals entering a clocked domain use synchronisers as appropriate.
- External pin inputs are sampled through the defined synchronisation or oversampling
  mechanism before their values enter control decisions.
- Reset is distributed synchronously within the chip clock domain and released through
  a synchroniser where required.
- During reset, loading and profile changes, output enables must force a safe external
  state.
- Power loss or deselection erases volatile programs; the host must reload and activate
  a profile after the design is selected again.

Multi-bit CDC must be verified structurally and with randomised phase tests. Gate-level
simulation alone is not a proof of CDC correctness.

## Pin allocation and physical interface

The device exposes:

- 8 dedicated input pins;
- 8 dedicated output pins;
- 8 bidirectional pins;
- clock and reset outside the 24 user pins.

The final use of the 24 pins is open. The allocation must account for:

- host transport, including flow control if used;
- profile loading if it uses a separate physical mode;
- protocol input, output and bidirectional functions;
- optional external clock input;
- recovery and safe-state behavior.

Functions may share pins only through a documented mode switch. The pin mux must never
allow two sources to drive one pad simultaneously, and profile changes occur only while
the relevant engines are quiescent.

Digital outputs and bidirectional pads do not provide protocol-specific electrical
layers. Pull-ups, series resistors, transceivers, level shifting, magnetics and similar
components belong on a documented Pmod or external board circuitry.

The exact pin map, output-enable polarity, host transport and clocking arrangement are
spec-freeze decisions.

## Open interface decisions

- host transport framing and physical pins;
- host message envelope field widths and byte order;
- AMBA variants for stream, control and memory interfaces;
- exact queue capacities and overflow policy;
- timestamp width, tick source and wrap behavior;
- fast-flag encoding and stale-result policy;
- final pin map and external clock arrangement;
- clock frequency and reset-release timing.


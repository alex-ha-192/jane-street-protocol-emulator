# Programming model

The chip is programmed through a loadable profile containing CPU programs, timed-engine
microcode, accelerator configuration, and pin/timing configuration. Hardware supplies
generic primitives; all protocol behaviour is expressed in software.

This document defines the programming contracts. Exact instruction encodings and
binary profile layouts remain open until the ISA is frozen.

## Processor organisation

### Encoder CPU

The encoder CPU consumes host commands and performs TX-side protocol processing:

- interpret protocol-defined command payloads;
- extract and construct fields;
- order payload data;
- request checksum or CRC operations;
- prepare transmit data and transaction descriptors;
- handle link state that can tolerate CPU execution latency;
- report completion, failure and events to the host.

It does not bit-bang non-deterministic software loops to meet a wire deadline.

### Decoder CPU

The decoder CPU consumes captured RX streams and events:

- parse incrementally;
- remove framing and escapes;
- reconstruct fields;
- validate lengths and checksums;
- maintain link state;
- emit host messages and outcomes;
- produce bounded fast decisions where the profile’s timing analysis proves they
  complete before the relevant deadline.

Encoder and decoder share one CPU ISA. The workload is format conversion and control,
not general arithmetic.

### Timed engines

Timed engines are small programmable FSMs, not protocol-specific peripherals. Each
engine has deterministic instruction timing, counters, a small programmable-microcode
store and sufficient registers for its loaded routine.

Generic timed operations include:

- wait for ticks, edges, levels or flags;
- drive or release outputs;
- set output enables;
- shift data in or out;
- sample input pins;
- compare readback against driven values;
- push captured data into a queue;
- pop transmit data from a queue;
- decrement counters and branch;
- branch on generic decision flags;
- emit an event;
- complete or abort.

A timed routine must always have an underflow, overflow, timeout and abort path. It
must not block forever waiting for a CPU or accelerator that has failed to respond.

## Shared CPU instruction set

One ISA is shared by the encoder and decoder CPUs. The exact encoding is not yet
fixed, but the instruction set must cover these categories:

- load/store and stack or link-register operations;
- register-to-register moves and comparisons;
- bit test, set, clear and toggle;
- bitfield extract and insert;
- byte and word load/store through queue and memory interfaces;
- shifts and rotates;
- add/subtract and counter operations;
- conditional branches and bounded loops;
- subprogram call and return, or an equivalent control mechanism;
- table and constant reads;
- descriptor and mailbox access;
- accelerator configuration, start, completion polling or interrupt/event handling;
- halt, illegal-instruction and error behavior.

The CPU must access stream queues through a defined back-pressure mechanism. Queue
access may stall the CPU; it must not stall a timed engine that owns an external-wire
deadline unless that behavior is explicitly part of the program's proof.

If programs and lookup tables share one SRAM macro, the instruction-fetch and data-read
scheduling policy must be specified. Any fetch conflict contributes to the CPU's
worst-case execution time.

## Timed-engine instruction set

The timed engines use a separate deterministic ISA. Their instructions execute with
fixed cycle costs except for explicit waits. A conceptual instruction set includes:

| Operation | Purpose |
|---|---|
| `WAIT_TICK` | Delay for a programmed number of timing ticks |
| `WAIT_EDGE` / `WAIT_LEVEL` | Wait for a sampled pin condition |
| `WAIT_FLAG` | Wait a bounded time for a generic decision |
| `DRIVE` / `RELEASE` | Set output values and output enables |
| `SHIFT_OUT` | Emit a programmed number of items |
| `SHIFT_IN` | Capture a programmed number of samples |
| `POP_TX` / `PUSH_RX` | Access stream queues |
| `READ_PINS` | Obtain a sampled input value |
| `COMPARE_READBACK` | Compare observed and driven data |
| `BRANCH` | Conditional or counted control flow |
| `EMIT_EVENT` | Report completion, error or timing information |
| `COMPLETE` / `ABORT` | End a routine in a defined state |

Waiting instructions have deadlines or a specified timeout branch. There is no
indefinite wait for a CPU, host or accelerator response.

The engine program may select routines and read argument registers supplied by a
transaction descriptor, but microcode is loaded as part of the profile rather than
rewritten during every transaction.

## Accelerators

Accelerators perform generic transformations selected by software. They do not parse
frames or contain protocol state.

A programmable CRC accelerator should support:

- polynomial configuration;
- CRC width, initially considered up to 32 bits;
- initial state and final XOR;
- input/output reflection or shift direction;
- state read/write for chunked processing;
- a final result or programmable expected-result comparison;
- explicit start, feed and finalise operations.

The encoder and decoder use the same primitive: the encoder updates a CRC and inserts
the result; the decoder updates a CRC and compares the result according to the loaded
program. The accelerator must not assume where frame boundaries occur or that a zero
residue means success.

A private accelerator instance per CPU avoids arbitration in deadline-sensitive paths.
Sharing is allowed only after its arbitration and worst-case latency are specified.
Other candidate generic accelerators include masked comparison, bit packing/unpacking,
barrel shifting, timestamps and stream movement.

## Memory and queue programming model

CPU programs need access to:

- instruction memory;
- constants and lookup tables;
- stream queues with defined back-pressure;
- descriptor and completion mailboxes;
- accelerator configuration and result registers;
- optional scratch memory if the ISA requires it.

A table lookup must not silently conflict with instruction fetch. The memory map and
arbitration policy are part of the CPU timing contract. Physical macros, widths and
depths are spec-freeze decisions, not assumptions in this document.

Queue operations use the AMBA stream contract chosen at spec freeze. The CPU may wait
on a queue; timed-engine queue operations use their deterministic access rules.

## Transaction descriptors and coordination

A descriptor selects a timed routine and provides generic arguments. At minimum it
should identify:

- profile epoch and channel;
- routine entry point;
- TX/RX queue identifiers;
- counts and timing parameters;
- completion-event destination;
- optional absolute start tick;
- fast-flag selector and timeout.

Descriptors are mailbox records and may travel over AMBA. They are not frame buffers.

Completion and exception events return at least:

- profile epoch and correlation ID;
- completion, abort, timeout or error reason;
- counts consumed or captured;
- status flags and timestamp.

A result is ignored unless its epoch and correlation still match the active operation.

## Accelerator calls

An accelerator call consists of configuration, zero or more data feeds, a finalise
operation and a result read. Calls must be bounded and cannot silently stall a timed
engine. If an accelerator is shared, the arbiter and its worst-case grant latency are
part of the timing proof.

Generic fast results may feed the non-AMBA flag path. The decoder or accelerator must
not infer protocol meaning; only the loaded program decides what a match, mismatch or
CRC value means.

## Loader and profile format

The loader is the host-facing programming path. It must:

1. stop or quiesce the CPUs and timed engines concerned;
2. select the correct memory or configuration target;
3. write encoder program, decoder program, timed-engine microcode, accelerator settings,
   pin map and timing parameters;
4. write version, profile identifier and integrity metadata;
5. read back or otherwise validate the image;
6. reset or initialise runtime state;
7. release all participating blocks together at a defined boundary.

Loader writes and runtime reads never overlap. The SRAM controller therefore needs a
write/read source mux, not a performance arbiter.

The exact flash or host protocol is a project decision. It need not be a separate
physical port if the host transport can carry profile messages.

The profile binary layout, addressing, endianness, integrity algorithm, and activation
register are open spec-freeze decisions.

## Toolchain deliverables

The competition requires a software side, not just programmable hardware. The project
must provide:

- an assembler for the CPU ISA;
- an assembler or assembler-like flow for timed-engine microcode;
- a profile packager or linker that combines programs and configuration;
- a reference CPU/engine model or simulator;
- example programs for demonstrated protocols;
- documentation describing the descriptor, queue, flag and accelerator contracts.

The toolchain and reference model should use the same instruction tables as the RTL
decoder so encoding and simulation cannot silently diverge.

## Open programming decisions

- CPU ISA encoding, register count and calling convention;
- timed-engine ISA encoding, microcode size and tick rules;
- interrupt or polling policy for CPUs;
- memory widths, depths and macro choices;
- descriptor and mailbox binary formats;
- queue and timestamp metadata widths;
- profile container and integrity format;
- accelerator set, CRC implementation and sharing policy;
- assembler, simulator and example-program scope.


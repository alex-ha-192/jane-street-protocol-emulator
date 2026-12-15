# Programming model

[`architecture.svg`](architecture.svg) is the canonical block diagram. The chip is
programmed through a loadable profile containing CPU programs, timed-engine microcode,
accelerator configuration, pin/timing configuration, the `host_packet_format` descriptor
and the `pin_fifo_format` descriptor. Hardware supplies generic primitives;
all protocol behaviour and both packet-format interpretations are expressed in software.

**No CPU or Pin FSM instruction encoding is frozen yet.** Everything below describes
required workload/contract categories and candidate implementation ideas until the ISA
and format schema are frozen.

## Processor organisation

### Encoder CPU

The Encoder CPU consumes host packets on Host Outgoing and performs TX-side protocol
processing:

- interpret the profile-configured host packet format;
- interpret protocol-defined command payloads;
- extract and construct fields;
- order payload data;
- request checksum or CRC operations;
- prepare transmit data and transaction descriptors;
- handle link state that can tolerate CPU execution latency;
- report completion, failure and events to the host.

It does not bit-bang non-deterministic software loops to meet a wire deadline.

### Decoder CPU

The Decoder CPU consumes captured entries from RX FIFO and events in the profile's
`pin_fifo_format`:

- parse incrementally according to the loaded wire protocol;
- remove framing and escapes;
- reconstruct fields;
- validate lengths and checksums;
- maintain link state;
- emit host packets through Host Incoming in the profile's `host_packet_format`;
- produce bounded fast decisions where the profile's timing analysis proves they
  complete before the relevant deadline.

Encoder and decoder may share one CPU ISA, but that is a working assumption, not a
fixed instruction set.

### Pin FSMs

Pin FSMs are small programmable FSMs, not protocol-specific peripherals. Each engine has
deterministic instruction timing, counters, a small programmable-microcode store and
sufficient registers for its loaded routine. It interprets RX FIFO and TX FIFO entries
according to the profile's `pin_fifo_format`.

Generic timed operations include (illustrative ideas, not frozen opcodes):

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

## ISA status

No CPU or Pin FSM instruction encoding is frozen. The intent is that the coder CPUs and
Pin FSMs eventually need generic capabilities such as data movement, field manipulation,
bounded control flow, queue and mailbox access, accelerator control and error paths.
The exact ISA form—shared CPU ISA, separate Pin FSM instruction formats, register
models, encodings and cycle costs—remains an open spec-freeze decision.

## Memory and queue programming model

CPU programs need access to instruction memory, constants and lookup tables, stream
queues with defined back-pressure, descriptor and completion mailboxes, accelerator
configuration and result registers, and optional scratch memory. Queue access may use
the decoder/encoder cycle budget and must not be allowed to unboundedly stall a Pin FSM.

A table lookup must not silently conflict with instruction fetch; the memory map and
arbitration policy are part of the CPU timing contract. Queue operations use the AMBA
stream contract chosen at spec freeze.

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

## Configurable packet formats

Model 1 makes the host packet format and pin-FIFO entry format software-defined. Each
profile carries two descriptors, interpreted by coder CPU software and Pin FSM microcode
respectively. Hardware supplies fixed storage/handshake mechanics and the minimum
sideband needed for safe queue and overflow behaviour.

The `host_packet_format` descriptor defines the packet format between the coder CPUs and
the host, including:

- framing, length and integrity handling;
- byte order;
- message class/opcode namespace and payload schema references;
- channel, correlation ID and epoch fields;
- status, truncation and event encodings;
- timestamp unit, width and wrap rule;
- maximum packet size and fragmentation behaviour;
- flow-control/credit or ACK/NAK policy;
- timeout and recovery rules.

The `pin_fifo_format` descriptor defines the entry format between the Pin FSMs and the
TX/RX FIFOs, including:

- physical entry width, packing and byte/bit order;
- data-field offsets and widths;
- start, end, abort and continuation tags;
- channel, transaction/event and status fields;
- timestamp source, unit, width and wrap rule;
- raw-capture packing where a profile uses raw capture;
- watermark, burst and drop/truncation behaviour.

The Loader writes both descriptors, read-backs or otherwise validates them, and refuses
activation if any field is invalid or incompatible with the fixed FIFO width/depth or
with the programs that will interpret it. Changing a packet format requires quiescing
the affected coder CPUs and Pin FSMs and reloading/activating the profile; it is not a
live runtime operation.

## Transaction descriptors and coordination

A descriptor selects a timed routine and provides generic arguments. At minimum it
should identify:

- profile epoch and channel;
- routine entry point;
- TX/RX queue identifiers;
- counts and timing parameters;
- completion-event destination;
- optional absolute start tick;
- fast-flag selector and timeout;
- packet/entry format context, if the descriptor needs to select among profiles or channels.

Descriptors are mailbox records in Flags/Mailbox and may travel over AMBA. They are not
frame buffers and do not override the profile's packet-format descriptors.

Completion and exception events return at least:

- profile epoch and correlation ID;
- completion, abort, timeout or error reason;
- counts consumed or captured;
- status flags and timestamp.

A result is ignored unless its epoch and correlation still match the active operation.

## Accelerator calls

An accelerator call consists of configuration, zero or more data feeds, a finalise
operation and a result read. Calls must be bounded and cannot silently stall a Pin FSM.
If an accelerator is shared, the arbiter and its worst-case grant latency are
part of the timing proof.

Generic fast results may feed the non-AMBA flag path from the Decoder or Accelerators.
They must not infer protocol meaning; only the loaded program decides what a match,
mismatch or CRC value means.

## Loader and profile format

The Loader is the host-facing programming path. It must:

1. stop or quiesce the Encoder/Decoder CPUs and Pin FSMs concerned;
2. select the correct memory or configuration target;
3. write Encoder program, Decoder program, timed-engine microcode, accelerator settings,
   pin map, timing parameters, `host_packet_format` and `pin_fifo_format`;
4. write version, profile identifier and integrity metadata;
5. read back or otherwise validate the image and all packet-format descriptors;
6. reset or initialise runtime state;
7. release all participating blocks together at a defined boundary.

Loader writes and runtime reads never overlap. The SRAM controller therefore needs a
write/read source mux, not a performance arbiter. Packet-format descriptors are validated
at the same quiescent boundary; they are not edited by programs during normal execution.

The profile manifest and Loader/bootstrap protocol are fixed. The exact flash or host
transport is a project decision. It need not be a separate physical port if the host
transport can carry profile messages, but the host must always be able to discover the
configured `host_packet_format` and `pin_fifo_format` before activating the profile.

The profile binary layout, addressing, endianness, packet-format descriptor schemas,
integrity algorithm, and activation register are open spec-freeze decisions.

## Toolchain deliverables

The competition requires a software side, not just programmable hardware. The project
must provide:

- an assembler for the CPU ISA;
- an assembler or assembler-like flow for timed-engine microcode;
- a profile packager or linker that combines programs, configuration and packet-format
  descriptors;
- tools or generated code for the fixed profile manifest and Loader/bootstrap protocol;
- a reference CPU/engine model or simulator;
- example programs for demonstrated protocols;
- documentation describing the packet-format descriptors, descriptor, queue, flag and
  accelerator contracts.

The toolchain and reference model should use the same instruction and packet-format
tables as the RTL decoders so encoding, parsing and simulation cannot silently diverge.

## Spec-freeze items

The open programming decisions are tracked with the architecture freeze list in
[`structure.md`](structure.md). No ISA or packet-format descriptor schema is frozen yet.


# Programming

Everything protocol-specific arrives as a **profile**, loaded through the Loader. The
hardware only supplies generic primitives.

## What's in a profile

- the Encoder and Decoder programs;
- Pin FSM microcode;
- accelerator and pin/timing configuration;
- the two packet layouts, `host_packet_format` and `pin_fifo_format`;
- a version, an identifier and an integrity check.

## Loading

The Loader pauses the CPUs and Pin FSMs concerned, writes everything, then checks the
image (integrity, and that the layouts fit the FIFO width and depth and agree wherever
two blocks share one). It sets up runtime state and releases every block together. A
partial or invalid profile never becomes active.

Loading and running never overlap, so the SRAM controller needs a simple mux, not an
arbiter. Profiles are volatile: the host reloads one after every power-up. The loading
protocol is fixed, so the host can ask what a chip is running before it activates.

## The four kinds of engine

**Encoder.** Parses host requests, picks fields apart and builds new ones, asks for CRC
or compare work, and emits a Mailbox entry, a Pin FSM command and TX entries. It handles
anything that can tolerate CPU latency, and never meets a wire deadline in a software loop.

**Decoder.** Reads the RX FIFO as it fills: strips framing, rebuilds fields, checks
lengths and checksums, and sends replies and notifications. It can make quick decisions
too, but only where the timing analysis proves it makes the deadline.

The CPU itself is in [coder-isa.md](coder-isa.md).

**Pin FSMs.** Small programmable engines with fixed timing, their own counters, and a
small microcode store. They can wait for ticks, edges, levels or flags; drive and
release outputs; shift data in and out; sample pins; compare readback with what was
driven; push and pop FIFO entries; count and branch; raise an event; finish or abort.
Every routine needs paths for underflow, overflow, timeout and abort, and must never
wait forever for a CPU.

**Accelerators.** Generic helpers a program configures, feeds and reads. They hold no
protocol state and don't find frame boundaries. Each CPU has its own set so nothing is
arbitrated in a timed path. The main one is a programmable CRC (polynomial, width up to
32 bits, initial value, final XOR, reflection, readable and writable state for chunked
input); the program decides what the result means. Other candidates: masked compare, bit
packing, barrel shifting, timestamps. Calls are bounded and never silently stall a Pin FSM.

## Commands, Mailbox entries, completions

- A **command** (Command FIFO) picks a Pin FSM routine and gives arguments: channel, routine, counts, timing, an optional start tick, a fast-flag selector, a timeout.
- A **Mailbox entry** tells the Decoder which transaction is in flight (channel, correlation ID, lengths) so it can put the answer back together from the RX stream.
- **Completion and error events** come back as RX entries carrying at least epoch and correlation, reason, counts and a timestamp. A result is ignored unless its epoch and correlation match what's active.

## Packet layouts

Both layouts belong to the profile and are checked at load time.

- `host_packet_format`: framing, length and integrity; byte order; message classes; channel, correlation and epoch fields; status, truncation and event encodings; timestamps; maximum size and fragmentation; flow control; timeouts and recovery.
- `pin_fifo_format`: entry width, packing and bit order; where data sits; entry types and tags; channel, transaction and status fields; timestamps; raw-capture packing; watermarks and overflow behaviour.

## Tools we need

An assembler for the CPU ISA, a flow for Pin FSM microcode, a profile packager, tools for
the loading protocol, a reference model, example programs for each protocol we claim, and
documentation of every contract above. The assembler, reference model and RTL decoder
should share one instruction table so they can't drift apart.

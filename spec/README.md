# Protocol emulator

A chip that sits between a host microcontroller and a handful of digital pins, and
speaks whatever protocol you load into it: UART, SPI, I²C and, if there's time, more.

The host sends it ordinary packets ("send these bytes to device 0x50"). The chip works
out the wire timing and drives the pins. Anything arriving from the pins is turned back
into packets for the host. There is no UART block, no SPI block, no I²C block. Each
protocol is a **profile**: a bundle of programs and settings loaded at start-up.

![Architecture](architecture.svg)

## Where to read

1. [structure.md](structure.md): what the blocks are and how data moves between them. Start here.
2. [interfaces.md](interfaces.md): the queues and buses between blocks, and what each block can count on from its neighbours.
3. [programming.md](programming.md): what a profile contains and how it gets loaded.
4. [coder-isa.md](coder-isa.md): the small CPU that parses and builds packets (provisional).
5. [protocols/](protocols/README.md): one document per protocol, once we have them.
6. [timeline.md](timeline.md) and [verification.md](verification.md).

If a document and `architecture.svg` disagree, the diagram wins; fix both.

## Words we use

- **Encoder / Decoder**: the two small CPUs. The Encoder turns host requests into pin work. The Decoder turns what the pins saw into replies.
- **Pin FSMs**: timed engines that actually wiggle and sample the pins.
- **Mailbox**: how the Encoder tells the Decoder "I just started transaction X". Only the two CPUs use it.
- **Command FIFO**: how the Encoder tells a Pin FSM which routine to run.
- **Fast flags**: a small word either CPU can write when a Pin FSM needs a quick yes/no mid-transaction.
- **TX / RX FIFO**: streams of entries to and from the Pin FSMs.
- **Profile**: everything needed to emulate one protocol (see [programming.md](programming.md)).

## "Model 1"

A profile defines two packet layouts: one between the host and the CPUs
(`host_packet_format`) and one between the CPUs and the Pin FSMs (`pin_fifo_format`).
Hardware only provides fixed-width queues with a few tag bits; the programs decide what
the fields mean. Only the loading procedure itself is fixed, so the host can always ask
a freshly powered chip what it is running.

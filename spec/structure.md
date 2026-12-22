# Structure

This is our entry to the Jane Street protocol emulator ASIC competition (IHP CMOS5L
through Tiny Tapeout, up to 8×4 tiles). The rules are in the
[announcement](https://blog.janestreet.com/protocol-emulator-asic-competition/).

## The idea

All protocol knowledge is software. The hardware offers generic primitives (drive a pin,
sample a level, count ticks, shift bits, compute a CRC) and a new protocol is a new
profile, never new hardware.

![Architecture](architecture.svg)

## The blocks

**Host side.** The host MCU talks UART. Bytes land in *Host Outgoing* (host to Encoder)
and leave through *Host Incoming* (Decoder to host). The *Loader* writes a profile into
the chip while everything else is paused, then starts it all together.

**The two CPUs.** The *Encoder* reads a host request and sets work in motion. The
*Decoder* collects whatever came back and builds the reply. They run the same
instruction set with different queues wired up ([coder-isa.md](coder-isa.md)). Each has
its own small SRAM for its program and a few accelerators (CRC and similar helpers).

**The pin side.** *Pin FSMs* do everything that has to be exact to the clock tick:
driving, sampling, waiting, timing out. They are programmable, but only with simple
operations. The *Pin MUX* routes them to the 24 pads (8 in, 8 out, 8 bidirectional) and
makes sure two sources never drive one pad.

**What connects them.**

| Link | Carries |
|---|---|
| TX FIFO (Encoder to Pin FSM) | What to put on the wire |
| Command FIFO (Encoder to Pin FSM) | Which routine to run |
| RX FIFO (Pin FSM to Decoder) | What was seen, and how it ended |
| Mailbox (Encoder and Decoder) | "Transaction X is in flight, expect this much" |
| Fast flags (CPUs to Pin FSM) | Quick decisions mid-transaction |

## A request, start to finish

1. The host sends a request packet.
2. The Encoder parses it, then pushes a Mailbox entry, a command for the Pin FSM, and the data to send.
3. The Pin FSM runs the routine, drives the pins, reads back, and writes what it captured plus a closing event into the RX FIFO.
4. The Decoder reads the Mailbox entry and the RX stream, and sends the reply to the host.

The Encoder never talks to the host directly; if it has to reject a request, it says so
through the Mailbox and the Decoder sends the reply.

Traffic nobody asked for (a sensor pushing data, say) has no Mailbox entry. The Decoder
notices RX data without one and sends the host a *notification* instead.

## Who handles what

| Timescale | Who | Examples |
|---|---|---|
| Within a bit | Pin FSMs and fast flags | Drive, sample, read back, time out |
| Around a bit time | The CPUs | Parse, check, prepare |
| A whole transaction | The host | Decide what to do next |

Some rules keep this honest:

- Nothing waits for a whole frame to be buffered before acting; everything streams.
- The host never takes part in a decision that has to land within a bit time.
- A fast decision carries an epoch number so a late one can't be mistaken for a current one.
- A protocol only counts as supported if its worst-case path meets the timing.

## What "frame" means

We use the word three ways, so be careful: the **wire frame** (a UART character, an SPI
chip-select interval, an I²C transaction), the **host packet** (what the host and CPUs
exchange), and the **internal frame** (a pre-encoded buffer, which is an optional
optimisation and not an interface).

## Scope

UART, SPI and I²C first; low-speed USB and 10 Mbit Ethernet if we can; others (JTAG,
SWD, CAN) are possible later. We only claim a protocol once its programs, timing trace
and tests exist. The brief rewards reprogrammability, novelty, verification and a clear
write-up over the count of protocols.

Constraints worth remembering: 130 nm, at most 8×4 tiles (SRAM macros allowed), 8
inputs, 8 outputs and 8 bidirectional pins plus clock and reset, and a demo-board clock
we know works at 60 MHz (a reference point, not a decision). Deliverables include the
RTL and tests, an assembler, example programs and documentation.

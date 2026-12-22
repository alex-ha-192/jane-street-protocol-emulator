# The coder CPU

*Provisional.* Instruction names and encodings aren't decided. This describes the shape
of the CPU and lists the operations it (and its accelerators) must offer.

The Encoder and Decoder are the same small CPU wired to different queues. It **streams**:
pop a word into a register, pull fields out of it, build new words, push them on. There's
no data RAM and no pipeline. If a protocol needs more state than the registers hold, that
state belongs somewhere else.

## Model

- Register fields are 5 bits wide, so the ISA can address 32 registers. The first implementation has 16 (`r0`–`r15`); numbers 16–31 are reserved so the file can grow without changing the encoding.
- `r0` always reads as zero and ignores writes. `r1`–`r3` are the ports. `r4` and up are ordinary registers (12 in the first implementation).
- The port numbers stay fixed whatever the register count. Writing a pop's result to `r0` throws it away.
- Program in a private SRAM; constants are immediates in the program.
- FIFO entries, Mailbox entries and registers are all 32 bits.
- Relative branches, one instruction per cycle apart from stalls.

## Ports

Reading a port register **pops** a queue; writing it **pushes**. If the queue is empty (or
full) the CPU stalls until it isn't.

| Port | Read | Write |
|---|---|---|
| `P1` (r1) | Pop the input FIFO | Push the output FIFO |
| `P2` (r2) | Pop the Mailbox | Push the Mailbox |
| `P3` (r3) | | Fast-flag word, or a command for the Pin FSM (Encoder only) |

Status isn't a port: reading it is its own operation, and marking a push as LAST is a
modifier on a write to `P1`.

"Input" and "output" depend on the CPU:

```
  Encoder:  Host Outgoing --> P1 --> TX FIFO          Decoder:  RX FIFO --> P1 --> Host Incoming
            Mailbox <------> P2 <--> Mailbox                    Mailbox <---> P2 <--> Mailbox
            Command FIFO <-- P3 --> Fast flags                              P3 --> Fast flags
```

Small details: `P3` picks its destination from one bit of the word, and a flag write skips the
queue so it's quick. An instruction pops a given port at most once, and a pop's tags are
captured with its data so the status describes it exactly. An operation that needs to
read its own destination can't target a port.

**Status** (read with its own operation) reports the tags of the last pop (LAST, EVENT, ERR, GAP,
VALID), sticky ERR and GAP, and two live bits: *Mailbox has something* and *input FIFO has
something*. Tag meanings are in [interfaces.md](interfaces.md).

## Operations the ISA needs

**Fields** are the workhorse. Almost everything a packet needs is "take these bits from
here, put them there".

- Extract a field (up to 32 bits) from any bit position of a register.
- Insert a field (up to 32 bits) at any bit position of a register.
- Position and width come from immediates *or* from registers.
- Optionally reverse byte or bit order on the way.
- Extract a field that straddles two registers.

**The rest.**

- Move, load an immediate, add an immediate.
- Branch if equal or not equal (to a register or an immediate); branch if zero or not zero; jump.
- Pop an entry and branch if it carried LAST: the packet ended early.
- Pop an entry and branch if it did *not* carry LAST: the packet ran long.
- Drain in one instruction: pop and discard until LAST.
- Push to the output FIFO with LAST (a modifier on a write to `P1`).
- Read the status into a register.
- Use ports as ordinary register operands.

Shifts, rotates, masks and merges are all field operations. Nothing so far has needed
AND, OR, XOR, subtract, call/return, a stack or a timer.

## Operations the accelerators need

Accelerators are generic, never named after a protocol ([programming.md](programming.md)).

- CRC and checksums with a configurable polynomial, width, initial value and reflection
- Bit stuffing and unstuffing (USB)
- Line coding such as NRZI and Manchester (USB, Ethernet)
- Parity (UART)
- Whole-word byte and bit reversal, for LSB-first versus MSB-first protocols

Whether each of these is an accelerator or just a short CPU loop comes down to whether
the loop meets the protocol's timing.

## How programs are written

A few conventions make streaming programs short and safe. Profiles follow them.

**End packets with a trailer word.** Only the trailer carries LAST. A program checks each
earlier pop for "ended early" and the trailer for "ran long", so short packets, long
packets and misaligned ones are all caught without extra instructions. A bad packet is
then drained to its LAST so the FIFO stays aligned.

```
 fine:       [hdr] [data] [data] [trailer+LAST]
 too short:  [hdr] [trailer+LAST]               LAST arrives where data was expected
 too long:   [hdr] [data] [data] [data] [trailer]   no LAST where the trailer should be
```

**Put totals in the header.** A stream can't be rewound, so anything the Mailbox entry
needs (like lengths) has to be known up front.

**Stream replies.** The reply header goes out before the data does, so it carries what was
declared. What the program only learns at the end goes in a trailer.

**Fail in one of two ways.** If nothing has been sent yet, *reject*: push a Mailbox entry
with a reserved marker and a reason, drain the packet, and let the Decoder reply. If
output has already started, *abort*: push an ABORT entry marked LAST so the Pin FSM
stops, then drain.

**Keep Mailbox entries small.** One profile-defined word that says which transaction it
is (channel, correlation ID, lengths), not what's in it. The Encoder pushes it *before*
the command, so the Decoder never sees results without it.

**Idle loops.** The Encoder just stalls waiting for a request. The Decoder polls the live
status bits: a Mailbox entry means a solicited transaction (read RX until LAST); RX data
with no Mailbox entry means an unsolicited notification.

## Timing

There's no timer, so a CPU can't time anything out. The bounds come from its neighbours:
complete packets arrive, every transaction ends in an event, and Pin FSMs have their own
timeouts ([interfaces.md](interfaces.md)). Pops are never speculative, which is one reason
for the simple single-stage design. A pipeline can wait until a fast protocol turns out
to be CPU-bound.

## Decisions so far

| Question | Answer |
|---|---|
| How do both CPUs write fast flags? | One port, `P3`; a bit in the word picks flag or command. Each CPU has its own flag word. |
| What if the RX FIFO overflows? | It drops whole packets and leaves a marker ([interfaces.md](interfaces.md#overflow)). |
| Can the chip act as a target on a bus? | Not in the first profile. |
| A request arrives during a notification? | The Pin FSM serialises the bus, so the notification finishes first. |
| Several channels held at once? | One held bus per Pin FSM; another channel is answered BUSY. |
| How many registers? | Fields are 5 bits (up to 32). Start with 16: `r0` zero, 3 ports, 12 general. Grow once real programs show how many are live. |

## Still open

- The instruction set itself: names and encoding.
- An assembler.
- The Pin FSM owner confirming every guarantee the CPUs lean on.

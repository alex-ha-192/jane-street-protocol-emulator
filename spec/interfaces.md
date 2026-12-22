# Interfaces

How the blocks talk to each other, and what each can count on from its neighbours.
[structure.md](structure.md) has the overview and [architecture.svg](architecture.svg) the picture.

## Host link

The host talks UART, and three things travel over it that are worth keeping apart:

- **Bytes**, which the UART moves (and carries across clock domains).
- **Host packets**: requests, replies, notifications. The profile decides their layout.
- **Loading**: one fixed format used to load a profile and to ask it what formats it uses.

The host shouldn't need to know which protocol the chip is speaking. So packets are
generic:

- A **request** names a channel and a target, carries opaque bytes to send, says how many bytes to read back, and can ask to keep the bus held for a follow-up request.
- A **reply** carries a status and the bytes that came back.
- A **notification** reports data or events nobody asked for.

Protocol details (START and STOP, addressing bits, bit order) live in the CPU programs.
The host still needs to know about the device it is talking to, such as its address and
what the bytes mean. If a profile exposes timestamps, its descriptor says where they
come from, how accurate they are and when they wrap.

## Buses between blocks

We've chosen AMBA for block interfaces (our choice, not a competition rule; the exact
variants aren't fixed). A stream transfer needs a contract whatever the variant: beat
width, tag bits, valid/ready, error and overflow signalling, ordering, reset behaviour.

Not on AMBA: the pin paths (drive, sample, readback), timing ticks, the fast-flag word,
and external inputs after synchronisation.

## Queues

Queues smooth over rate differences. They don't rescue a missed wire deadline. Every
queue is bounded and has defined behaviour when full, empty or stale. A CPU that pops an
empty queue or pushes a full one simply **stalls** until it can go on.

| Queue | From → to | Layout | Worth knowing |
|---|---|---|---|
| Host Outgoing | Host → Encoder | `host_packet_format` | Shows a packet only once it's complete |
| Host Incoming | Decoder → Host | `host_packet_format` | May cross clock domains |
| TX FIFO | Encoder → Pin FSM | `pin_fifo_format` | Running dry triggers a defined fallback |
| RX FIFO | Pin FSM → Decoder | `pin_fifo_format` | Can't push back on the pins, so it can overflow |
| Command FIFO | Encoder → Pin FSM | Command word | Shared with Pin FSM microcode |
| Mailbox | Encoder ⇄ Decoder | Profile-defined word | One FIFO each way; CPUs only |

Entries are one register wide (32 bits for now). Hardware provides the width, depth,
handshake and the tag bits below; what the bits mean belongs to software.

### Tag bits

Every entry travels with a few tag bits next to its data word. (The set is provisional
and cheap to change once the Pin FSM side settles.)

```
   tag bits                               data word (32 bits)
┌──────┬─────┬─────┬─────┬───────┐   ┌──────────────────────────────────┐
│ LAST │ EVT │ ERR │ GAP │ VALID │ + │ payload; its type is in the word │
└──────┴─────┴─────┴─────┴───────┘   └──────────────────────────────────┘
```

| Tag | Meaning |
|---|---|
| LAST | Ends a packet, transaction or burst |
| EVENT | Not data; the word says what happened |
| ERR | This entry looks wrong (parity, framing, bit-stuffing, coding) |
| GAP | Entries were lost just before this one |
| VALID | How many bytes of the last word are real |

The CPU also gets a "sticky" ERR and GAP that stay set until the first pop after a LAST.
Facts about a whole transaction (done, aborted, counts) go in entries, not tags.

### What the CPUs can count on

- Host Outgoing only shows a complete packet, and packet boundaries are marked.
- Every Pin FSM transaction ends with exactly one EVENT entry carrying LAST, even after a timeout, abort or overflow.
- A Mailbox entry is visible before the matching command reaches the Pin FSM.
- After an ABORT entry the Pin FSM throws away TX entries up to LAST.
- A held bus times out in the Pin FSM, which releases the bus and reports an unsolicited event.
- Overflow never splits a packet (below).

### Overflow

The RX FIFO can't tell the pins to wait, so it has to lose data tidily. If a push
doesn't fit, it drops the rest of that packet *through its LAST*, then writes a single
marker entry (GAP plus LAST; one slot is always kept free for it). The Decoder sees a
short, properly closed packet marked GAP, so packet boundaries and Mailbox pairing
stay in step. A marker with no Mailbox entry becomes an unsolicited event with GAP.

```
 pushed:  a1 a2 a3(LAST)   b1 b2 b3(LAST)     <- FIFO fills partway through b
 stored:  a1 a2 a3(LAST)   [GAP+LAST]         <- b dropped, marker closes it
```

## Fast flags

Sometimes a Pin FSM needs a quick answer mid-transaction ("did the checksum match?").
Each CPU has its own flag word, written through its `P3` port
([coder-isa.md](coder-isa.md)) and read by the Pin FSMs. For now: four flags whose
meaning the profile chooses, plus a four-bit epoch written together so they can't get
out of step. The width is easy to widen.

```
 7      4 3      0
┌────────┬────────┐
│ epoch  │ flags  │
└────────┴────────┘
```

A Pin FSM ignores a flag whose epoch doesn't match its current operation, and always
has a safe fallback for a flag that is late or missing. Flag latency is bounded and
documented.

## Clocks, reset and pins

- **Clock:** one chip clock, with enables for programmable timing.
- **Crossings:** between host and chip domains use async FIFOs or request/ack, never single bits on a bus. One-bit controls use synchronisers; pin inputs follow a documented synchronisation or oversampling rule.
- **Reset:** synchronous in the chip domain; outputs go to a safe state during reset, loading and profile changes.
- **Pins:** 8 inputs, 8 outputs, 8 bidirectional, plus clock and reset. The allocation has to cover the host UART (optionally with flow control), profile loading, the protocol itself and recovery. A pin may do two jobs only through a documented mode switch, and the Pin MUX never lets two sources drive one pad. Pull-ups, transceivers and level shifters go on an external Pmod.

# Asynchronous design

> **Status: experimental, retained for reference.** Synchronous AMBA-based cores are the default (see `architecture.md`, `handshake.md` and `verification.md`). This asynchronous design is not expected to be the final implementation; it is kept in case it turns out to be useful later.

How the protocol emulator's asynchronous logic is built and verified. See `architecture.md` for the block diagram.

## Approach

Most processing is asynchronous, in the style of the AMULET processors: stages pass tokens with request/acknowledge handshakes instead of sharing a clock. A stage runs as soon as its input is ready and its output has space, and stalls otherwise.

- **Encoding: bundled data.** Data travels on ordinary wires alongside a request wire. The request is delayed so it always arrives after the data has settled. Dual-rail (QDI) encoding needs no delay matching but roughly doubles wires and logic, which the area budget can't afford.
- **Signalling: 2-phase.** One toggle of `req` is one token; one toggle of `ack` acknowledges it.
- **Stage controller: click stages.** Every handshake stage is built from flip-flops and simple gates, so it goes through the standard Tiny Tapeout flow (Yosys, OpenROAD, STA) without hand-drawn cells.

## The click stage

A click stage is a pipeline register that clocks itself (Peeters et al., around 2010). It has:

- **`phase`**, one flip-flop recording whether the stage has passed an odd or even number of tokens. It drives both `ain` and `rout`.
- **The click function**, `(rin ⊕ phase) ∧ ¬(aout ⊕ phase)`: a new token is waiting, and the next stage has taken the last one.
- **A data register**, ordinary flip-flops clocked by `click`.

When `click` rises it captures the data and toggles `phase`. Toggling `phase` makes the click function false again, so the stage produces exactly one pulse per token. The pulse width is clock-to-Q of the phase flop plus the gate delay.

```systemverilog
// 2-phase click stage: one token = one toggle of req
module click_stage #(parameter int W = 8) (
  input  logic         rst_n,
  input  logic         rin,  output logic ain,
  input  logic [W-1:0] din,
  output logic         rout, input  logic aout,
  output logic [W-1:0] dout
);
  logic phase, click;
  // fire when a new token has arrived and the next stage has taken the last one
  assign click = (rin ^ phase) & ~(aout ^ phase);
  always_ff @(posedge click or negedge rst_n)
    if (!rst_n) begin phase <= 1'b0; dout <= '0; end
    else        begin phase <= ~phase; dout <= din; end
  assign ain  = phase;
  assign rout = phase;  // in silicon: through a matched delay (see below)
endmodule
```

### One token through a stage

Everything starts at 0.

| Event | rin | phase | aout | click | Result |
|---|---|---|---|---|---|
| Idle | 0 | 0 | 0 | 0 | Nothing waiting |
| Upstream toggles req | 1 | 0 | 0 | 1 | Token waiting, slot free: fire |
| Click edge | 1 | 1 | 0 | 0 | Data captured, phase flips, pulse ends. Upstream acked, token passed on. |
| Upstream sends another token early | 0 | 1 | 0 | 0 | Next stage hasn't taken the last token: wait |
| Downstream acks | 0 | 1 | 1 | 1 | Slot free: fire |
| Click edge | 0 | 0 | 1 | 0 | Second token captured |

### Back-pressure

A stage never fires until the next stage has acknowledged its previous token. A slow stage therefore stalls everything behind it, tokens queue, and nothing is overwritten or lost. No extra logic is needed for this.

### Why not plain gates

An AND gate such as `en = rin & ~aout` has no memory. Under a 4-phase handshake it drops its request as soon as the next stage acks, while its own input is still high, and then fires again for the same token when the ack resets. The result is a duplicated token. A stage controller needs state that remembers it has already passed the current token on. A Muller C-element provides that as an AND gate with hold. In a click stage the `phase` flop provides it.

Plain gates also glitch when two inputs change at nearly the same time. In an async circuit a glitch on a stage-control signal acts as a clock edge, so it captures garbage. Gates are fine for combining signals within a stage, such as a select bit with a click, but not for sequencing tokens between stages.

## Building larger circuits

- **Pipeline:** click stages in a chain or ring. Combinational logic sits on the data path between one stage's `dout` and the next stage's `din`.
- **Fork, one stage feeding two:** the click waits until both downstream acks match `phase`.
- **Join, two inputs into one stage:** the click waits until both upstream requests differ from `phase`.
- **Steer, for branches:** a select bit decides which output's request toggles. The other output stays put.
- **Merge:** two paths rejoin into one stage. This is safe only when the two paths can never carry tokens at the same time. Otherwise it needs an arbiter.

## Matched delays

In bundled data, a stage's request must reach the next stage after the data has settled through the logic between them. Each `rout → rin` wire therefore carries a delay chain at least as long as the slowest logic path on the matching data, at the slow corner, plus margin.

- **Build delay chains from buffer cells** and mark them `keep` and `dont_touch`. Synthesis otherwise removes them silently.
- **Data-path hold times** are fixed the usual way: STA reports violations, and buffers are added on the data path.

## Timing analysis

- **Generated clocks:** each `click` net is declared as a generated clock, so STA can analyse the flops it drives.
- **Checks STA covers:** the click pulse width against the flops' minimum pulse width, setup and hold on each data register, and each matched delay against its logic path. Run at both the fast and slow corners.
- **What STA does not prove:** that the handshake protocol is correct. That is covered by verification.

## Arbitration

Back-pressure orders tokens along one path. It can't choose between two *independent* sources that ask for the same resource with no ordering between them. That needs an arbiter.

An arbiter is a handshake circuit built around a **mutex**: two cross-coupled gates plus a filter that keeps the outputs low until the gates have settled. If two requests arrive within picoseconds, the cross-coupled pair can go metastable. Delaying one request does not prevent this, it only moves the moment of collision. What does work is waiting: the chance of still being unresolved falls off as roughly e^(−t/τ). τ is a technology constant, very roughly tens of picoseconds at 130 nm, and is not given in the standard-cell data.

### Where arbitration is needed

| Resource | Competing sources | Proposed handling |
|---|---|---|
| SRAM-E, SRAM-D | Loader and core | **Avoid it.** The loader writes only while the core is held in reset, so the two never compete. |
| Acceleration blocks | Encoder and decoder | **Preferred: pin each block to one core.** For example, checksum generation belongs to the encoder and checksum checking to the decoder. No arbitration. |
| Any block that truly must be shared | Encoder and decoder | **A clocked arbiter**, described below. |

### Clocked arbiter

Where sharing can't be avoided, the decision is made on a clock edge:

1. Each request passes through a two-flop synchroniser.
2. A clocked round-robin or fixed-priority choice grants one requester.
3. The grant returns to the async domain as an ordinary handshake.

The logic is a handful of gates, so timing closes at any clock that can be supplied. It reuses the clock and synchroniser cells already needed at the host and pin interfaces. The cost is about 2–3 clock cycles of latency per arbitration, roughly 40–60 ns at 50 MHz. That is invisible for UART, SPI and I2C. For 10BASE-T and low-speed USB, keep shared blocks out of the per-bit loop.

The cores and pipelines stay asynchronous. Only requests to shared resources touch the clock.

### Unclocked arbiter

If a clock is not available at a sharing point, use a cross-coupled NAND mutex followed by a generous delay chain, 1–2 ns, before the grant is used. Every arbitration pays the delay. Verify in gate-level simulation by driving both requests a few picoseconds apart and checking that exactly one grant results, without glitches.

## Clock and timing boundaries

The asynchronous domain meets clocked or externally timed logic at:

- **The host interface.** Host-side buffers cross between the host's timing and the async domain.
- **The pin interface.** A bank of timed serializer and capturer engines with programmable dividers and mode registers, written by the loader at program time (see `architecture.md`). Its timing towards the pads is the emulated protocol's, not a chip clock.
- **The decoder → engine flag path.** CRC and address-match results must reach the engines before the ACK slot — one bit time, roughly 1 µs at 1 Mbps CAN. Whatever the core's internal style, this is the one place where core latency feeds a wire deadline: it is on the block diagram and in the verification plan.
- **Clocked arbiters**, if any.

Each crossing uses synchronisers on the signals entering a clocked domain. Reset is distributed synchronously and released through a synchroniser.

## Lessons from AMULET

Manchester's AMULET processors ran ARM code asynchronously. AMULET1 used 2-phase micropipelines, AMULET2e switched to 4-phase, and AMULET3 ran ARMv4T, Thumb included. Most of their circuits were drawn by hand; they did not go through a synchronous standard-cell flow. Ideas worth reusing:

- **Register locks.** If a core pipelines, issuing an instruction locks its destination register and writeback unlocks it. A later instruction that reads a locked register stalls until it is free.
- **Colour bits for speculative fetch.** Each fetched instruction carries a colour bit. A taken branch flips the current colour, and execute discards instructions of the old colour instead of flushing the pipeline.
- **Halt on idle.** A core waiting on an empty buffer has no tokens moving and draws almost no dynamic power.
- **Arbitrate as little as possible.** AMULET needed arbiters at its memory port and interrupt input. Every arbiter removed is a hard circuit removed.

## Verification

1. **Simulation with randomised delays.** cocotb drivers and responders wait a random time before every handshake edge, so each block is tested against neighbours of any speed.

   ```python
   async def send(dut, data):
       dut.din.value = data
       await Timer(random.randint(1, 5), "ns")  # data settles before request
       dut.rin.value = 1 - dut.rin.value         # 2-phase: toggle = one token
       await Edge(dut.ain)
   ```

2. **Protocol assertions without a clock.** Assertions trigger on signal changes instead of clock edges.

   ```systemverilog
   // bundled data: din must not change while a token is in flight
   always @(din) assert (rin == ain) else $error("din changed with request pending");
   ```

   A watchdog fails the test if a request goes unacknowledged for longer than a set time, which catches deadlock.

3. **Scoreboard against reference models.** A Python model of each core's instruction set runs the same program, and the test compares the sequence of outputs. Async logic has no cycle count, so the check is on order and values, not timing. For each protocol, a reference converter maps a wire frame to the expected host-link frame and back (see `host-link-format.md`), so the comparison is on host-link frames, not raw pin samples.

4. **Gate-level simulation with real delays** at the fast and slow corners. This is the only test that catches a matched delay that is too short or was removed by synthesis.

5. **Formal checks, if time allows.** SymbiYosys with `multiclock on` treats each click as a clock and can prove the handshake rules and that tokens are never lost or duplicated.

## Fallback

The Tiny Tapeout flow assumes synchronous designs. If the async timing setup or gate-level checks cannot be closed in time, a clocked core with the same req/ack interfaces can replace an async core without changing the rest of the architecture. One click-stage pipeline should go through hardening and precheck early, to prove the flow before both cores depend on it.

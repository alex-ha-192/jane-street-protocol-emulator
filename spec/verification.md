# Verification strategy

The test plan targets synchronous AMBA-based cores by default. It is also written to pass for the optional asynchronous req/ack cores in `async.md`, which remain an experiment rather than the expected final implementation. The exact AMBA variants are fixed at spec freeze.

1. **Randomised stimulus in simulation.** cocotb drivers and responders vary the timing of external events and bus responses, so each block is tested against neighbours of different speeds. AMBA transfers are checked on clock edges; the async variant uses randomised handshake edges.
2. **Bus-protocol assertions at every boundary**, plus watchdogs that fail a test if a transfer stalls unboundedly, which catches deadlock. AMBA cores check these on clock edges; the async variant checks req/ack on signal changes.
3. **Reference converters, the golden test.** For each protocol, a Python model maps a wire frame to the expected host-link frame and back (see `host-link-format.md`). The test compares host-link frames and events — order and values, not timing — which is exactly what the host trusts.
4. **Gate-level simulation with real delays** at the fast and slow corners. This catches boundary timing, CDC problems and the decoder → engine auto-ACK control path against the ACK-slot deadline. For the asynchronous variant it is also the only test that catches a matched delay that is too short or was removed by synthesis.
5. **Formal checks, if time allows.** SymbiYosys runs single-clock proofs on the synchronous cores: AMBA protocol rules, transfer conservation, no overwrite, reset behaviour, and bounded response. AMBA compliance properties depend on the variants chosen at spec freeze. The asynchronous variant would need `multiclock on` to treat each click as a clock, and would remain limited by matched-delay and glitch assumptions.


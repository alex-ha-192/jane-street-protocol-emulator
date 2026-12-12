# Verification strategy

The test plan is written to pass unchanged whichever core style ships: asynchronous cores per `async.md`, or the documented clocked-core fallback behind the same req/ack interfaces.

1. **Randomised delays in simulation.** cocotb drivers and responders wait a random time before every handshake edge, so each block is tested against neighbours of any speed.
2. **Handshake assertions without a clock**, plus watchdogs that fail a test if a request goes unacknowledged, which catches deadlock.
3. **Reference converters, the golden test.** For each protocol, a Python model maps a wire frame to the expected host-link frame and back (see `host-link-format.md`). The test compares host-link frames and events — order and values, not timing — which is exactly what the host trusts.
4. **Gate-level simulation with real delays** at the fast and slow corners. This is the only test that catches a matched delay that is too short or was removed by synthesis. It includes the decoder → engine flag path against the ACK-slot deadline.
5. **Formal checks, if time allows.** SymbiYosys with `multiclock on` can prove the handshake rules and that tokens are never lost or duplicated.

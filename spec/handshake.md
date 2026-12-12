# Handshake protocol

Internally, every stage boundary is a bus interface. The synchronous default uses AMBA, with the exact AMBA variant TBD at spec freeze. The asynchronous 2-phase req/ack click-stage variant is documented in `async.md` but is not expected to be the final implementation. Nothing outside the core assumes the core internal style.

Timed buses replace AMBA only at the boundaries, where the chip meets something with its own time base: the host link, the flash/loader port, the SRAM macro cycles inside each SRAM controller, and the pin engines (protocol timing from programmable dividers). Which bus is which, and what travels on each, is listed in `architecture.md`.


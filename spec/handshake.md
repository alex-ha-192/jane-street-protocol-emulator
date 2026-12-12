# Handshake protocol

Internally, every stage boundary is a request/acknowledge token bus. On the async side this is 2-phase on click stages (see `async.md`); on the clocked fallback the same handshake interface wraps a clocked core, so nothing outside the core changes.

Timed buses replace handshakes only at the boundaries, where the chip meets something with its own time base: the host link (host-timed; APB or whatever AMBA interface fits), the flash/loader port, the SRAM macro cycles inside each SRAM req/ack controller, and the pin engines (protocol timing from programmable dividers). Which bus is which, and what travels on each, is listed in `architecture.md`.

# Protocol profiles

One document per protocol, written once the profile is actually developed (no
placeholders). None exist yet.

Each should cover: roles and rates, pins and channels, the two packet layouts it uses,
what the Encoder, Decoder and Pin FSMs do, how it uses commands, the Mailbox and flags,
a timing trace, known limits, and the error and truncation cases we test.

UART, SPI and I²C come first; low-speed USB and 10 Mbit Ethernet are stretch goals. If
a protocol needs something new, the answer is a new *generic* operation or accelerator,
never a block named after the protocol.

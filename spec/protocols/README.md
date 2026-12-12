# Protocol profiles

Files in this directory describe loadable software profiles for the protocol emulator.
They are not specifications for dedicated hardware blocks.

Each protocol profile should eventually document:

- supported roles and directions;
- target wire rates and timing tolerances;
- external electrical hardware, if any;
- required pins and channel allocation;
- encoder and decoder program behaviour;
- timed-engine routines;
- accelerator configuration;
- descriptor and flag usage;
- host-link messages and protocol-defined payloads;
- complete transmit and receive timing traces;
- known limits and unsupported behaviour;
- verification cases, including error and truncation paths.

The baseline demonstrations are UART, SPI and I²C. Low-speed USB and 10 Mbit Ethernet
are stretch goals. JTAG, SWD, PS/2 and CAN may be documented as further experiments.

Protocol-specific hardware is prohibited by the architecture. If a profile requires a
new primitive, it may motivate a new generic operation or accelerator, but not a UART,
SPI, I²C or other named-protocol block.

Exact profile and program formats are defined in `../programming.md`. No complete
profile binaries are committed until the ISA and toolchain are frozen.

Add UART, SPI, I²C or other protocol documents here only when they contain a developed
profile and corresponding evidence; do not reserve empty placeholder files.

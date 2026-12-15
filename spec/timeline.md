# Protocol emulator: timeline

## Note

This schedule is a project plan and is not set in stone. The competition deadline is
fixed.

## Competition deadlines

Work starts Sunday 13 December 2026. Submission closes at **11:59pm AoE on Monday
18 January 2027**. The target shuttle is March 2027.

## Phases

| Phase | Dates |
|---|---|
| Spec and architecture freeze | 13 – 16 Dec |
| CPU, Pin FSMs, queues, Loader and pin mux | 16 – 23 Dec |
| Christmas (light) | 24 – 27 Dec |
| CPU/engine toolchain and baseline protocols | 28 Dec – 5 Jan |
| Flexibility, integration and sign-off | 5 – 11 Jan |
| Verification and hardening | 16 Dec – 11 Jan, continuous |
| Write-up and submission packaging | 11 – 15 Jan |
| Spare days | 15 – 18 Jan |

## Milestones

| Date | Milestone | Gate |
|---|---|---|
| Wed 16 Dec | Spec frozen | `architecture.svg` accepted as the canonical block diagram. Structure, UART/Loader transport, `host_packet_format` and `pin_fifo_format` schemas, CPU/engine ISAs, pin plan and AMBA family agreed. Model 1 software-defined packet formats confirmed. SRAM macro choice confirmed. Toolchain skeleton, fixed profile manifest and profile format defined. |
| Wed 23 Dec | First program runs | Program and packet-format descriptors loaded through the Loader drive a UART transmit path through a Pin FSM and Pin MUX in simulation. Synthesis and SRAM macro smoke test completed. |
| Tue 5 Jan | Baseline complete | Encoder, Decoder and Pin FSMs work together. UART, SPI and I2C profiles pass semantic and timing simulation with their configured packet formats. Assembler/reference model and example programs exist. Design passes precheck. |
| Mon 11 Jan | Feature freeze | Timing met after place-and-route. Gate-level simulation passes. Queue, packet-format, Loader, CDC and error-path tests pass. Anything unfinished is cut. |
| Fri 15 Jan | Internal submission | Repository public. Architecture, ISA, toolchain, example programs and verification write-up complete. Final GDS/precheck artifacts available. |
| Mon 18 Jan | Deadline | Submission closes at 11:59pm AoE. |

## Required submission contents

The public repository must include:

- RTL;
- tests;
- a passing Tiny Tapeout GDS/precheck run;
- architecture and instruction-set documentation;
- assembler/toolchain and example protocol programs;
- verification documentation and any novel techniques introduced.

If a gate is missed, cut scope at that point rather than later. A smaller set of protocols
with strong architecture, timing evidence and verification is preferable to unfinished
coverage across many protocols.

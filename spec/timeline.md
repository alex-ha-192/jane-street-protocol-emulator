# Protocol emulator: timeline

## Note

This isn't set in stone by any means.

## Deadlines

Work starts Sunday 13 December 2026. Submission closes Monday 18 January 2027.

## Phases

| Phase | Dates |
|---|---|
| Spec | 13 – 16 Dec |
| Cores, buffers, loader, pin interface | 16 – 23 Dec |
| Christmas (light) | 24 – 27 Dec |
| Two cores, three protocols | 28 Dec – 5 Jan |
| Flexibility and sign-off | 5 – 11 Jan |
| Verification and hardening | 16 Dec – 11 Jan, continuous |
| Write-up | 11 – 15 Jan |
| Spare days | 15 – 18 Jan |

## Milestones

| Date | Milestone | Gate |
|---|---|---|
| Wed 16 Dec | Spec frozen | Block diagram, host link format, ISA, pin map, core style and AMBA bus family agreed. SRAM macro choice confirmed. |
| Wed 23 Dec | First program runs | One core, flashed over the loader, sends UART through the buffers and pin interface in simulation. |
| Tue 5 Jan | Baseline complete | Encoder and decoder together. UART, SPI and I2C pass in simulation. Full design passes precheck. |
| Mon 11 Jan | Feature freeze | Timing met after place and route. Gate-level simulation passes. Anything unfinished is cut. |
| Fri 15 Jan | Internal submission | Repo public. Docs and verification write-up done. |
| Mon 18 Jan | Deadline | Submission closes. |

If a gate is missed, cut scope at that point rather than later.

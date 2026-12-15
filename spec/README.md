# Spec documents

## Source of truth

[`architecture.svg`](architecture.svg) is the canonical top-level block diagram. It is
authoritative for block names, block boundaries, data-flow direction and the main
AMBA stream boundaries shown on the diagram. If prose and the block diagram disagree,
fix the diagram and the prose together.

Precedence of the spec documents:

1. `architecture.svg` — block names, top-level topology and directions.
2. `interfaces.md` — host transport, AMBA, queue, clock/reset and pin contracts.
3. `programming.md` — profile contents, configurable packet formats, ISA requirements and loader.
4. `protocols/*` — concrete host packet formats, pin-FIFO formats and payload schemas.
5. `verification.md` — verification strategy and required cases.

`structure.md` is the architecture narrative around the diagram. `timeline.md` is the
project plan. No CPU or Pin FSM ISA is frozen yet; `programming.md` lists requirements
and candidate ideas, not an instruction encoding.

## Architecture terminology

Use the labels in `architecture.svg` in prose:

| SVG label | Meaning |
|---|---|
| Host MCU | External host MCU |
| UART | Host transport |
| Host Incoming | Host-centric queue for packets from Decoder to host |
| Host Outgoing | Host-centric queue for packets from host to Encoder |
| Loader | Profile load, validation and activation path |
| Decoder | Decoder CPU and its SRAM-D |
| Encoder | Encoder CPU and its SRAM-E |
| Accelerators | Generic accelerators, private per CPU in the preferred implementation |
| SRAM | Private program/constant SRAM for the adjacent CPU |
| Flags/Mailbox | Combined block providing fast decision flags and descriptor/completion mailbox services |
| RX FIFO / TX FIFO | Pin-side stream queues with profile-defined entry formats |
| Pin FSMs | Programmable timed engines |
| Pin MUX | Routing, direction and safe-reset mux |
| Pins | Eight inputs, eight outputs and eight bidirectional pads |

`Host Incoming` and `Host Outgoing` are named from the host's point of view:

- `Host Incoming` is fed by the Decoder and read by the host.
- `Host Outgoing` is written by the host and consumed by the Encoder.

## Configurable packet formats: model 1

The project uses **model 1: software-defined packet formats**. Two packet formats are
configured at programming time by the loaded profile:

- the packet format between the coder CPUs and the host (`host_packet_format`);
- the entry format between the Pin FSMs and the TX/RX FIFOs (`pin_fifo_format`).

Programming time means profile load and activation through the Loader. It is not live
runtime reconfiguration: changing a packet format requires quiescing the affected
blocks and reloading/activating a profile.

In model 1, hardware provides fixed transport/storage mechanics (UART bytes, AMBA
handshakes, FIFO width/depth, valid/ready, start/end/abort and overflow/truncation
sideband). The profile supplies format descriptors, and the coder CPUs and Pin FSM
microcode interpret them in software. There is no dedicated hardware protocol parser or
packetiser block in `architecture.svg`; if one is added later it must appear as a
generic block in the diagram.

The Loader must validate that the configured formats fit the fixed hardware envelope
and that the Decoder, Encoder and Pin FSMs agree on them before activation.

One format remains fixed: the **profile manifest and loader/bootstrap protocol** that
the host uses to load, validate and activate a profile and discover its configured
runtime format.
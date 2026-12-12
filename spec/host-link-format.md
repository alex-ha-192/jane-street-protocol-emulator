# Host-link format

The stable interface between the chip and the host. The decoder emits host-link frames; the encoder consumes them. Host firmware is written once against this format and is not touched when protocols are added: a new protocol is a new chip program, provided it maps onto the existing frame kinds.

## Layers

Two layers, both to be fixed at spec freeze:

- **Transport framing** — how payloads are delimited on the physical link to the RP2350: length, flow control, link CRC. Carries host-link frames and events as payloads.
- **Host-link frames** — the semantic payload, below.

## Host-link frame

| Field | Contents | Why |
|---|---|---|
| Kind | I2C write, I2C read-data, SPI chunk, CAN data, CAN remote, UART burst, USB packet, raw capture … | Which wire-level thing this was |
| Address / ID | I2C address, CAN identifier, endpoint … | Link-level identity |
| Payload | Clean, destuffed, deframed bytes | The part the host acts on |
| Link status | CRC good/bad, ACK/NAK by far end, arbitration lost, stretched, timeout, truncated | Results of decisions the chip made while the frame streamed |
| Timestamp (coarse) | Divider tick at frame boundaries | Analysis, baud measurement |
| Reply spec (tx direction) | Target address, expected length, ACK policy | What the encoder needs to build the wire frame |

## Events

Not everything is a frame. Events carry bus errors, collisions, disconnects, stretch timeouts and buffer overruns ("frame dropped"). Without them the host is blind to half of reality.

## Raw capture

The escape hatch. When the program cannot or should not parse — sniffer mode, an exotic line code, debugging — a frame of kind *raw capture* carries the wire samples and the host parses in firmware. This stops the format from having to anticipate every protocol; it relies on the deadline table in `architecture.md` being elastic enough for host-side parsing.

## Canonicalisation level

Canonicalise at the level the wire naturally delimits: an I2C transaction (with phase markers for write-then-read), a CAN frame, a USB packet. The host assembles multi-packet transfers. If the chip canonicalises above the wire's natural unit, the format grows semantic teeth and becomes a protocol stack.

## Consequences

- **The host trusts the chip.** Link status means the host does not recheck CRCs or re-parse wire formats; correctness concentrates in the chip's programs. The golden test is a reference converter per protocol (see `verification.md`): wire frame in → expected host-link frame out, and back.
- **Sizing.** Host-link frames are usually smaller than wire frames (destuffed, deframed). Raw capture is the buffer sizing case.

## Open

Field widths, the kind list, the transport framing, byte order and the host-link AMBA variant: agree at spec freeze (16 Dec, see `timeline.md`).


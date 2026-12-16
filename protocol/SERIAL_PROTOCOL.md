# Flipper Party serial protocol

Status: draft v1. Physical UART pins are intentionally unassigned until both carrier-board pinouts are verified.

## Transport
- UART, 115200 baud, 8 data bits, no parity, 1 stop bit.
- Common ground; TX and RX crossed.
- Compatible 3.3 V TTL only. Never connect RS-232 voltage levels.
- GPIO assignments are board-profile settings, not inferred from the ESP32-S2 module name.

## Frame
All multibyte integers are little-endian.

| Field | Size | Meaning |
|---|---:|---|
| SOF | 2 | Bytes 0x46 0x50 (FP) |
| Version | 1 | Protocol version, initially 0x01 |
| Type | 1 | Message type |
| Sequence | 1 | Sender sequence, wraps at 255 |
| Length | 2 | Payload length, maximum 256 |
| Payload | 0–256 | Message-specific data |
| CRC16 | 2 | CRC-16/CCITT-FALSE over Version through Payload |

## Message types

| Type | Name | Direction | Payload |
|---:|---|---|---|
| 0x01 | HELLO | Both | Empty |
| 0x02 | HELLO_ACK | Both | Firmware major, minor, patch (3 bytes) |
| 0x10 | HOST_START | Flipper to ESP32 | Empty |
| 0x11 | HOST_STOP | Flipper to ESP32 | Empty |
| 0x20 | STATUS | ESP32 to Flipper | State byte, player count byte |
| 0x21 | PLAYER_JOINED | ESP32 to Flipper | Player ID, name length, UTF-8 name (1–20 bytes) |
| 0x22 | PLAYER_LEFT | ESP32 to Flipper | Player ID |
| 0x30 | ERROR | Both | Error code byte |

## Parser requirements
- Accept partial frames across reads.
- Reject unsupported versions and lengths above 256.
- Verify CRC before dispatch.
- Resynchronise at the next SOF after malformed input.
- Never allocate from an unchecked length field.
- Ignore unknown message types safely.
- A missing HELLO_ACK must not block the Flipper UI; show disconnected and allow retry.

## CRC
CRC-16/CCITT-FALSE: polynomial 0x1021, initial value 0xFFFF, non-reflected, final XOR 0x0000. Check vector: ASCII 123456789 produces 0x29B1.

## Compatibility
Increment the protocol version only for an incompatible wire-format change. New message types must not change existing message meanings.

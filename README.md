# Flipper Party

Flipper Party is an independent offline multiplayer party-game project for Flipper Zero and compatible ESP32-S2 expansion boards.

The intended experience is a portable arcade host: the ESP32 creates a local Wi-Fi game room, friends join from their phones using a browser, and the Flipper acts as the physical host console. No internet connection or phone app should be required during play.

## Confirmed hardware

- AIO Board V1.4 (3-in-1): ESP32-S2-SOLO-2U module.
- Multi Board v2.6: ESP32-S2-SOLO module.

Both are ESP32-S2 family devices. Their carrier-board UART wiring and boot/flash details are not yet verified. See [board notes](hardware/BOARDS.md).

## Project status

**Early implementation — connection-test firmware source has been added. It has not yet been built or tested on physical hardware.**

## System design

- **Flipper Zero:** host controls, session status, player list and scoreboard.
- **ESP32-S2:** local Wi-Fi access point, browser game server and authoritative game state.
- **Phones:** browser-based player interface.

See [Architecture](docs/ARCHITECTURE.md), [Roadmap](docs/ROADMAP.md), and [serial protocol](protocol/SERIAL_PROTOCOL.md).

## Current implementation

The ESP-IDF project in `firmware/esp32s2` starts an open Wi-Fi network named `FlipperParty` and serves an initial mobile landing page at `http://192.168.4.1/`. The page is only a connection-test placeholder; joining players and games are not implemented yet.

## Development principles

1. Keep the Flipper interface responsive and memory-conscious.
2. Keep real-time multiplayer traffic on the ESP32 rather than routing it through the Flipper.
3. Make game rules authoritative on the host, not trusted to individual phones.
4. Build and test in small stages; do not put unverified firmware on the Flipper.
5. Keep board-specific wiring separate from shared ESP32-S2 game/server code.
6. Do not guess UART pins, flash size, or boot procedure.

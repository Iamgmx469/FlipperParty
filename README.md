# Flipper Party

Flipper Party is an independent offline multiplayer party-game project for Flipper Zero and a compatible ESP32 Wi-Fi board.

The intended experience is simple: one device hosts a local Wi-Fi game room, friends join from their phones using a browser, and the Flipper acts as the physical host console. No internet connection or phone app should be required during play.

## Project status

**Early foundation — hardware and first game are not yet selected.**

This repository is being built from scratch. It is not a fork of ProtoPirate or Hotspot Arcade.

## Intended system

- **Flipper Zero:** host controls, session status, player list and scoreboard.
- **ESP32 board:** local Wi-Fi access point, browser game delivery and authoritative game state.
- **Phones:** browser-based player interface.

See [Architecture](docs/ARCHITECTURE.md) and [Roadmap](docs/ROADMAP.md).

## Development principles

1. Keep the Flipper interface responsive and memory-conscious.
2. Keep real-time multiplayer traffic on the ESP32 rather than routing it through the Flipper.
3. Make game rules authoritative on the host, not trusted to individual phones.
4. Build and test in small stages; do not put unverified firmware on the Flipper.
5. Confirm the exact ESP32 board before choosing board-specific firmware and flashing steps.

## Hardware

A Flipper Zero and a compatible ESP32 Wi-Fi board are expected. The exact ESP32 model is not yet confirmed, so board-specific implementation is intentionally pending.

## Build status

No firmware or game client has been implemented yet. The first milestone is a minimal, testable connection and lobby prototype.

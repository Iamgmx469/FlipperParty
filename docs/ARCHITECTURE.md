# Flipper Party — Architecture

## Goal

Create an offline multiplayer party-game system with three cooperating parts: a Flipper Zero host console, an ESP32 network/game server, and browser clients on players' phones.

This is an original implementation. Hotspot Arcade is a reference for the overall product concept only; its source code and assets are not being copied into this repository.

## Responsibilities

### Flipper Zero

The Flipper is the physical host console. Its responsibilities should stay deliberately small:

- Start and stop a game session.
- Show connection and server status.
- Show joined players.
- Let the host select a game and manage a round.
- Display scores and the final results.

The Flipper should not relay every phone action. That would add avoidable latency and put unnecessary load on its limited resources.

### ESP32

The ESP32 is the local network server and referee:

- Create the local Wi-Fi network.
- Serve the phone browser application.
- Maintain the authoritative lobby and game state.
- Validate player actions and calculate results.
- Send compact status and scoreboard updates to the Flipper over a serial link.

The exact ESP32 model must be confirmed before selecting its SDK, partition layout, Wi-Fi implementation, or flashing procedure.

### Phone browser client

Each player joins the local network and opens the game page:

- Join with a display name.
- See the lobby and game instructions.
- Send actions to the ESP32.
- Receive state updates and results.

The client should be mobile-first, readable on small screens, and usable without internet access.

## Communication model

Proposed links:

- Phone browser ↔ ESP32: local WebSocket connection for live game events, with ordinary HTTP for page delivery.
- ESP32 ↔ Flipper: framed serial messages over the GPIO UART.

The serial protocol should use explicit message types, bounded payload sizes, a protocol version, and a checksum. It should tolerate partial reads, malformed frames, disconnects, and reconnects.

## State ownership

The ESP32 owns the authoritative session state:

- Session lifecycle.
- Player identities and connection status.
- Current game and round.
- Validated player actions.
- Scores and final standings.

The Flipper displays and controls this state. Phone clients render it and submit player actions, but do not decide scores or outcomes.

## Reliability and safety

- Start with a small number of connected clients and increase only after testing.
- Bound all incoming message sizes and validate every action.
- Handle a player disconnecting or refreshing without corrupting the session.
- Keep the Flipper UI non-blocking.
- Avoid dynamic memory growth during a live round where practical.
- Add serial and game-state diagnostics before adding more game features.
- Do not flash a board until the board model and recovery procedure are known.

## Initial vertical slice

The first working prototype should do only this:

1. Flipper starts a session.
2. ESP32 starts its local Wi-Fi network and reports ready.
3. A phone opens the local game page.
4. A player joins and appears in the Flipper lobby.
5. Flipper can end the session cleanly.

This validates the hardware link, networking, browser delivery, and player lifecycle before game mechanics are introduced.

# Flipper Party — Roadmap

This roadmap prioritises a stable foundation over a large feature list.

## Stage 0 — Project foundation

- [x] Create a clean repository.
- [x] Document the system boundaries and responsibilities.
- [x] Define the first end-to-end prototype.
- [x] Identify both photographed boards as ESP32-S2 family modules.
- [ ] Confirm Flipper firmware target and available build workflow.

## Stage 1 — Hardware and connection proof

- [x] Select ESP-IDF 5.x with ESP32-S2 target for the shared firmware base.
- [ ] Verify each carrier board's flash size and boot/USB procedure.
- [ ] Verify and document UART wiring and safe power expectations for each board.
- [x] Draft a bounded, versioned serial protocol.
- [ ] Implement and test the serial handshake after UART pins are verified.
- [ ] Show ESP32 connection/ready status on the Flipper.
- [ ] Test disconnect, reconnect, and malformed-message handling.

## Stage 2 — Local lobby

- [x] Add initial ESP32 SoftAP and browser landing-page source.
- [ ] Start and stop the Wi-Fi session from the Flipper.
- [ ] Serve a minimal mobile-friendly join page.
- [ ] Allow a player to enter a display name.
- [ ] Show joined players on the Flipper.
- [ ] Handle leaving, refreshing, and duplicate names.

## Stage 3 — First game

- [ ] Choose the first game with the project owner.
- [ ] Define rules and state transitions before implementation.
- [ ] Implement authoritative game logic on the ESP32.
- [ ] Add the phone interface.
- [ ] Add host controls and scoreboard on the Flipper.
- [ ] Test with multiple phones and reconnect scenarios.

## Stage 4 — Expand carefully

- [ ] Add a reusable game lifecycle.
- [ ] Add further games one at a time.
- [ ] Add session configuration and player limits.
- [ ] Add automated protocol and game-rule tests.
- [ ] Produce repeatable builds and release notes.

## Release gate

A feature is not considered ready merely because it compiles. It must pass the relevant simulator or hardware tests, recover cleanly from common failure cases, and avoid regressions in the existing Flipper menu and session flow.

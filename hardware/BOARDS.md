# Supported hardware

## Confirmed from owner photographs

Both expansion boards contain an ESP32-S2 family module. They can share the ESP32-S2 firmware target, but carrier-board wiring remains board-specific.

### AIO Board V1.4 (3-in-1)
- PCB marking: AIO BOARD V1.4.
- ESP32 module marking: ESP32-S2-SOLO-2U (external antenna variant).
- Additional markings: NRF24, CC1101, BLE, ESP32.
- Dedicated connector marked WIFI.

### Multi Board v2.6
- PCB marking: Multi Board v2.6.
- Module marking: ESPRESSIF ESP32-S2-SOLO.

## Shared software target

Keep network and game-server code common. Isolate carrier-board differences in board profiles.

## Not yet verified

The photos do not establish UART GPIO assignments, function-switch requirements, flash size, PSRAM presence, or whether both boards expose identical UART wiring. Do not guess UART pins or flash settings.

## First hardware test

1. Test one board at a time.
2. Confirm its Wi-Fi module is selected/enabled according to its instructions.
3. Flash only a matching ESP32-S2 build after confirming its USB/boot procedure.
4. Verify the local access point and browser page.
5. Add Flipper UART only after TX, RX and GND are verified.
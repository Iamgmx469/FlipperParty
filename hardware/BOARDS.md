# Supported hardware

## Confirmed from owner photographs

Both expansion boards contain ESP32-S2 family modules. They can share the ESP32-S2 firmware target, but carrier-board wiring and peripherals remain board-specific.

### AIO Board V1.4 (3-in-1)

Visible markings:
- PCB: `AIO BOARD V1.4`.
- ESP32 module: `ESP32-S2-SOLO-2U` (external-antenna module variant).
- Other board markings: `NRF24`, `CC1101`, `BLE`, and `ESP32`.
- Separate connector marked `WIFI`.
- USB-C connector on the board edge.
- Header marked `ESP32 LEADS OUT PINS`.

The board's product manual describes a function switch with three modes: red for NRF24, green for ESP32/Wi-Fi, and blue for CC1101. Select the ESP32/Wi-Fi mode for Flipper Party Wi-Fi testing. Do not assume the switch position from a photo alone; use the board's LED indication.

### Multi Board v2.6

Visible markings:
- PCB: `Multi Board v2.6`.
- ESPRESSIF module: `ESP32-S2-SOLO`.

Its carrier-board USB and UART details still need separate confirmation.

## Shared software target

Keep network and game-server code common. Isolate carrier-board differences in board profiles.

Espressif's module datasheet confirms the ESP32-S2-SOLO-2U is the external-antenna version of the ESP32-S2-SOLO-2 family and documents the module's UART and USB-capable peripherals. This module-level pinout is not the same thing as the carrier board's exposed connector pinout.

## Not yet verified

The photos and generic product manual do not establish:
- Which GPIOs from the AIO top header are connected to UART0 or other usable UART pins.
- Whether the Flipper GPIO header connects directly to the ESP32 UART on either board.
- The exact USB-C data routing and whether each board enumerates as a native USB device in its current firmware.
- The Multi Board's USB/boot procedure.
- Exact flash size and PSRAM variant on either assembled board.

Do not infer carrier-board UART wiring from the ESP32 module datasheet. Do not connect guessed pins or apply external voltage to GPIO.

## First hardware test sequence

1. Test one board at a time.
2. On AIO V1.4, select ESP32/Wi-Fi mode and verify the green mode LED.
3. Identify the USB data path and boot/flash procedure for that exact board.
4. Build and flash only after the USB/boot method and flash configuration are known.
5. Verify the FlipperParty access point and browser page.
6. Add Flipper serial communication only after TX, RX, and GND are confirmed from a board schematic or safe continuity test.

## References

- [Espressif ESP32-S2-SOLO-2 / SOLO-2U datasheet](https://documentation.espressif.com/esp32-s2-solo-2_esp32-s2-solo-2u_datasheet_en.pdf)
- [AIO V1.4 generic product instruction manual](https://manuals.plus/asin/B0D9BXNN6H.pdf)

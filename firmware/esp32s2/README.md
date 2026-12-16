# ESP32-S2 firmware

Shared firmware starting point for the two confirmed boards:

- AIO Board V1.4 with ESP32-S2-SOLO-2U.
- Multi Board v2.6 with ESP32-S2-SOLO.

The first milestone is a standalone local Wi-Fi access point and browser landing page. Flipper UART integration is held until each carrier board's TX/RX pin mapping is verified.

## Toolchain

Use Espressif ESP-IDF 5.x and select the ESP32-S2 target:

    cd firmware/esp32s2
    idf.py set-target esp32s2
    idf.py build

The carrier boards may differ in flash size and boot arrangements. Confirm specifications before selecting flash settings or flashing.

## Prototype behavior

- Creates an open local Wi-Fi network named FlipperParty.
- Uses the ESP32 SoftAP gateway at 192.168.4.1.
- Serves a mobile-friendly landing page.
- Does not yet communicate with the Flipper or implement games.
- Does not use the AIO board's NRF24 or CC1101 hardware.

Do not flash until the exact board and its USB/boot procedure are confirmed. Test one board at a time. Never guess UART pins.

# Legacy ExpressLRS 3.x firmware for the E32 transmitter and 433 MHz receiver

This folder preserves the original working firmware from commit `9cf338`. The binaries identify their version as `ver.unknown`, so the exact tagged 3.x release is not available from the image metadata. The firmware files themselves are kept byte-for-byte from the original `Firmware` folder. Both contain the US433-Wide regulatory domain (domain 7) and no binding UID.

## Files

- `TX-ESP32-US433-Wide-WiFi.bin` is the original TX app for a Web UI update.
- `TX-ESP32-US433-Wide-UART.zip` contains a serial bundle with `bootloader.bin`, `partitions.bin`, `boot_app0.bin`, and the original `firmware.bin`. Use flash addresses `0x1000`, `0x8000`, `0xE000`, and `0x10000`, respectively.
- `RX-ESP8285-US433-Wide-WiFi.bin.gz` is the original RX image gzip-compressed for a Web UI update.
- `RX-ESP8285-US433-Wide-UART.bin` is the original raw ESP8285 image for UART flashing at `0x00000`.
- `SHA256SUMS` lists the checksums for the four firmware deliverables.

The TX UART support files come from the official ExpressLRS 3.4.0 artifact set. The source commit for the original app uses the same ESP32 PlatformIO version (`espressif32@6.4.0`) and `min_spiffs.csv` partition layout. The app in the bundle remains your original commit `9cf338` image.

## Flash and bind

Use this folder to restore the working 3.x TX/RX pair. After flashing, verify both devices show US433-Wide and use the same binding phrase. These 3.x files are incompatible over the air with the 4.1.0 pair in the sibling `4.1.0` folder.

## Source

Original firmware files from the parent `Firmware` directory, with commit metadata `9cf338`. The ESP32 serial support binaries are from [ExpressLRS 3.4.0](https://github.com/ExpressLRS/ExpressLRS/releases/tag/3.4.0), whose commit is `499697ca7efc099050868d30578368a75df63d72`.

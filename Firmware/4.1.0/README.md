# ExpressLRS 4.1.0 firmware for the E32 transmitter and 433 MHz receiver

These files use the official ExpressLRS 4.1.0 release (a9d4a9c) with the pin maps and radio power settings extracted from the working 3.0 firmware. Both devices are configured for US433-Wide (domain 7). No binding UID or phrase is embedded. Set the same binding phrase on the TX and RX after flashing.

The TX keeps its GPIO assignments, RF-switch pins, and power table. The RX keeps its ESP8285 GPIO and radio settings. Each image has a new flash discriminator so settings saved by the old firmware do not override this release's embedded configuration.

## Files

- `TX-ESP32-US433-Wide-WiFi.bin` is for the TX Web UI firmware update.
- `TX-ESP32-US433-Wide-UART.zip` is the standard ESP32 serial bundle. Flash `bootloader.bin` at `0x1000`, `partitions.bin` at `0x8000`, `boot_app0.bin` at `0xE000`, and `firmware.bin` at `0x10000`.
- `RX-ESP8285-US433-Wide-WiFi.bin.gz` is for the receiver Web UI firmware update.
- `RX-ESP8285-US433-Wide-UART.bin` is the raw ESP8285 image for UART flashing at `0x00000`.
- `SHA256SUMS` lists the checksums for all four firmware deliverables.

## Before flashing

1. Keep a copy of the original 3.0 TX and RX binaries from the parent `Firmware` folder.
2. While each device still runs 3.x, open its ExpressLRS Web UI. Save `hardware.json` from the Hardware page if you edited the layout. Export the TX model configuration from the Import/Export page. Record any custom Options, home Wi-Fi details, and the binding phrase or UID you need to restore.
3. Update both devices to 4.1.0 before testing. ExpressLRS 4.x cannot bind to a 3.x receiver.

ELRS 4 replaced SPIFFS with LittleFS, so custom Web UI settings from 3.x may be erased during the upgrade. Preserve them first. The pin and RF power profiles from the supplied 3.0 firmware are already included in these files.

## Flash and bind

Flash the TX with its Wi-Fi `.bin` or UART ZIP. Flash the receiver with its Wi-Fi `.bin.gz` or UART `.bin`. After both boot, verify version 4.1.0 and US433-Wide, then set the same binding phrase on both devices. The images leave the binding phrase unset so it can be chosen locally.

For a bench check, keep the powered TX connected to an antenna or suitable dummy load. Check binding, handset channel movement, telemetry, and failsafe. A physical radio-link test has not been performed while preparing these files.

## Source images

Official firmware source: [ExpressLRS 4.1.0](https://github.com/ExpressLRS/ExpressLRS/releases/tag/4.1.0) and its [Web Flasher artifact set](https://expresslrs.github.io/web-flasher/). The TX base image SHA-256 is `750561e16fabb8fca79371540f07722a6b22d12c4005984eb9cbdecd98592e71`. The RX base image SHA-256 is `3ab5ef476f6d16243ac69ceb27923543d726a6e590439897e7483cff431e43e6`. The release commit is `a9d4a9cb5b5687c4c9d7e9e7fbdf44ad93651da6`.

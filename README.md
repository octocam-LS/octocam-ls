# Octocam LS firmware

Firmware for the Octocam light-barrier senders and camera triggers. The devices download their
updates from this repository: in a device's web app, enter your home WiFi under **Home WiFi**
(2.4 GHz) and tap **Update Firmware**. The device reads `version.txt` from its folder and, if it
differs from the version it runs, installs the `.bin` next to it and restarts. Settings and
pairings are kept.

Devices with older firmware (with a "Firmware Update" file upload instead) can't do this yet:
install the current version once over USB with the
[Octocam Firmware Update](https://octocam-ls.github.io/octocam-flasher/) page.

| Folder | Device |
|---|---|
| `firmware/LS_ESP32C6` | LS sender, XIAO ESP32-C6, normal LED |
| `firmware/LS_ESP32C6_RGB` | LS sender, XIAO ESP32-C6, RGB LED |
| `firmware/LS_ESP32S3` | LS sender on the LILYGO T-Energy-S3 |
| `firmware/LS_IV_ESP32C6` | LS IV sender, XIAO ESP32-C6, 18650 + 12 V UPS board |
| `firmware/LS_ESP8266` | legacy LS sender, Wemos D1 mini |
| `firmware/trigger_esp32oled` | trigger, ESP32-C3 with OLED |
| `firmware/Trigger_ESP8266_Touch` | legacy trigger, Wemos D1 mini, touch button |
| `firmware/OctocamBT_C3` | Octocam BT (Bluetooth camera remote), ESP32-C3 |

Each folder holds exactly two files: `version.txt` (the version string, no newline) and
`<Folder>.bin` (the app image as built by Arduino, not a merged image).

## Releasing a new version

1. Bump `FIRMWARE_VERSION` in the sketch.
2. Compile with the board settings below and copy the build's `<Folder>.ino.bin` here as `<Folder>.bin`.
3. Write the same version string into that folder's `version.txt`.
4. Commit and push. Devices see the new version on their next Update Firmware.

| Folder | Board settings (arduino-cli FQBN) |
|---|---|
| LS_ESP32C6, LS_ESP32C6_RGB, LS_IV_ESP32C6 | `esp32:esp32:XIAO_ESP32C6` |
| LS_ESP32S3 | `esp32:esp32:esp32s3:CDCOnBoot=cdc,FlashSize=16M,PartitionScheme=app3M_fat9M_16MB,PSRAM=opi` |
| trigger_esp32oled, OctocamBT_C3 | `esp32:esp32:esp32c3:PartitionScheme=min_spiffs` |
| LS_ESP8266, Trigger_ESP8266_Touch | `esp8266:esp8266:d1_mini:eesz=4M2M` |

The triggers start with the optocoupler wiring (the standard). From trigger_esp32oled 1.3.1 and
Trigger_ESP8266_Touch 1.3.1-8266-touch on, a trigger built without an optocoupler is switched in its
web app with "Invert Trigger" (saved on the trigger), so the same file serves both wirings.

# ScoreboardControl firmware

Firmware updates for ScoreboardControl scoreboards. The iPhone app reads
`firmware.json` and offers an update when a board is running an older
version. Nothing installs until the person taps **Install**.

| Model | Board | File |
|---|---|---|
| E1003 | ScoreboardControl 10 | `E1003-<version>.bin` |
| E1001 | ScoreboardControl 7 | `E1001-<version>.bin` |

## Publishing a new version

Build settings (Tools menu, in *each* sketch window — they can differ):
Board **XIAO_ESP32S3**, PSRAM **OPI PSRAM**, Flash Size **8MB**,
Partition Scheme **Default with spiffs (3MB APP/1.5MB SPIFFS)**.
Without OPI PSRAM the ScoreboardControl 10 can't start. Check
`build/<board>/build.options.json` before publishing.

1. In the sketch, raise `FIRMWARE_VERSION` (for example `"1.2"`).
2. Arduino IDE: **Sketch → Export Compiled Binary**. In the sketch's
   `build` folder, take the file ending in `.ino.bin` (not `.merged.bin`
   or `.bootloader.bin`).
3. Rename it `E1003-1.2.bin` or `E1001-1.2.bin` and upload it here
   (**Add file → Upload files**).
4. Edit `firmware.json`: set that model's `version` and `file`, and write a
   short `notes` line. Commit.

Users see the update the next time they open the app near their board
(the app checks at most once an hour; GitHub can take up to 5 minutes to
serve the new list).

Use the same Partition Scheme for every build, and keep the old .bin files
here in case you need to go back.

# MediNow_7B: kiosk GUI (Waveshare ESP32-S3-Touch-LCD-7B)

> **Backend link:** this sketch sends each cart line to the backend ESP32-S3 (see `backend/`) over UART. Wire 7B **TX (GPIO 43) → backend GPIO 17**, 7B **RX (GPIO 44) → backend GPIO 18**, and **GND → GND**. Details: `backend/display_side/README.md`. Set `MEDINOW_LINK` to 0 in `MediNow_7B.ino` to run the screen without the backend.
>
> `lv_conf.h` in this folder goes into your Arduino `libraries` folder (see step 2 below), not into the sketch.


## One-time setup
1. **Board package:** Boards Manager → install **esp32 by Espressif Systems**, version 3.x.
2. **LVGL library:** use the LVGL 9.5 that Waveshare provides for this board:
   - Unpack `LVGL_v9.5.0.7z` into your Arduino `libraries` folder (usually `Documents/Arduino/libraries`). It is in the MediNow_Arduino.zip download and in Waveshare's repo (github.com/waveshareteam/ESP32-S3-Touch-LCD-7B, `examples/Arduino/libraries`); it is not stored in git because of its size (74 MB).
   - **Replace** `libraries/lv_conf.h` with the `lv_conf.h` in this folder. The only change is `LV_USE_STDLIB_MALLOC = LV_STDLIB_CLIB`, so LVGL uses PSRAM instead of a 64 KB pool that is too small for MediNow.
3. Copy the `MediNow_7B` folder into your sketchbook and open `MediNow_7B.ino`.

## Tools menu
| Setting | Value |
|---|---|
| Board | ESP32S3 Dev Module |
| Flash Size | 16MB (128Mb) |
| PSRAM | OPI PSRAM |
| Partition Scheme | **Custom** (uses `partitions.csv` in the sketch folder: 8 MB app). The sketch is about 3.4 MB, so the "3MB APP" schemes are too small. |
| USB CDC On Boot | Enabled (for Serial Monitor over USB) |
| Upload Speed | 921600 |

Then **Upload**. The first compile takes a few minutes because of the images and fonts.

## Where to add your hardware code
In `MediNow_7B.ino`:
- `ui_on_dispense_request(product, quantity)` is called on CONFIRM & DISPENSE, once for each medicine in the cart.
- The dispensing screen plays a timed animation. To follow the real motor instead, see `ui_dispense_finished()` in `src/ui/ui.h`.
- `ui_on_admin_access()` is called by the Admin Access button.

Both run in the LVGL task, so start the motor from another task or a flag checked in `loop()` rather than blocking there.

## Troubleshooting
- **"Sketch too big":** set Partition Scheme to **Custom** so `partitions.csv` is used, and check that Flash Size is 16MB. Avoid the 32M schemes.
- **Boot loop or blank screen:** check that PSRAM is set to **OPI PSRAM**.
- **Changes in `src/` aren't picked up:** Arduino caches builds. Close and reopen the sketch, or change any line in the `.ino`.

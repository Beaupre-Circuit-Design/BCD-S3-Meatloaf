# Meatloaf firmware for BCD-S3-Meatloaf

The Meatloaf firmware lives in the `firmware/meatloaf` submodule (upstream:
https://github.com/idolpx/meatloaf). This folder holds the board support that
still has to be added to that tree.

## Add the board to Meatloaf

1. Copy `pinmap/bcd-s3-meatloaf.h` to `firmware/meatloaf/include/pinmap/`.
2. In `firmware/meatloaf/include/pinmap.h`, add it to the ESP32 S3 list:

   ```c
   #include "pinmap/bcd-s3-meatloaf.h"
   ```

3. Add this environment to `platformio.ini.sample` (and to your local `platformio.ini`):

   ```ini
   [env:bcd-s3-meatloaf]
   extends = esp32_base
   board = esp32-s3-wroom-1-n16r8
   build_flags =
       ${env.build_flags}
       -D PINMAP_BCD_S3_MEATLOAF
       -D SD_CARD
       -D MEATLOAF_CARD_DETECT_HOTPLUG
       -D ENABLE_PARALLEL
       -D ENABLE_CONSOLE
       -D ENABLE_CONSOLE_TCP
   ```

4. Start the board's sdkconfig from the other N16R8 (octal PSRAM) board:

   ```sh
   cp sdkconfig.freenove-esp32-s3-wroom-1 sdkconfig.bcd-s3-meatloaf
   ```

5. Build and flash: `./build.sh -e bcd-s3-meatloaf -cb`, then upload the filesystem once.

The upstream-friendly route is a pull request to idolpx/meatloaf with these
three changes.

## Hardware notes that matter to the firmware

| Function | GPIO | Notes |
|---|---|---|
| IEC ATN in | 4 | 74LVC3G17 Schmitt buffer, not inverted |
| IEC CLK in / out | 5 / 16 | out via 74LVC1G06, **inverted** open-drain |
| IEC DATA in / out | 6 / 17 | same |
| IEC SRQ in / out | 7 / 46 | same |
| IEC RESET in / out | 15 / 45 | out via 74LVC1G06 |
| microSD CLK/CMD/D0-D3 | 12/11/13/14/9/10 | 4-bit SDMMC, 10k pull-ups |
| microSD card detect | 20 | low = card present |
| Parallel D0-D7 | 1,2,42,41,40,39,38,21 | LSF0108 to 5V |
| Parallel PC2 / PA2 / FLAG2 | 47 / 48 / 3 | second LSF0108; pull-ups on the 5V side |
| LED WiFi / Bus / RGB | 18 / 8 / 19 | WiFi and Bus active low |
| Button A | 0 | BOOT |

- `IEC_SPLIT_LINES`, `IEC_INVERTED_LINES`, `IEC_SPLIT_SRQ` and `IEC_SPLIT_RESET`
  must all be set (the pinmap does it).
- ATN has no output driver, so Meatloaf cannot act as bus controller (IECHost)
  on this revision.
- The IEC output-driver inputs have 10k pull-downs: while the ESP32 boots or is
  held in reset the bus is released. GPIO45/46 are strapping pins and expect
  exactly that (low at reset).
- GPIO35/36/37 are used by the module's octal PSRAM and are not connected.

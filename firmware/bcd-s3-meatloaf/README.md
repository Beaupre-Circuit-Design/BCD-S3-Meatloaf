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

4. Start the board's sdkconfig from `foenix-s3-ml`. It has the same N16R8 flash,
   octal PSRAM and partition settings, and its console is on UART0 (GPIO43/44) at
   2 Mbps, which is where the CH343P is wired. Then turn off its secondary
   USB-Serial-JTAG console, because GPIO19/20 (the native USB pins) are the IEC ATN
   output and the card detect on this board:

   ```sh
   cp sdkconfig.foenix-s3-ml sdkconfig.bcd-s3-meatloaf
   sed -i -e 's/^# CONFIG_ESP_CONSOLE_SECONDARY_NONE is not set/CONFIG_ESP_CONSOLE_SECONDARY_NONE=y/' \
          -e 's/^CONFIG_ESP_CONSOLE_SECONDARY_USB_SERIAL_JTAG=y/# CONFIG_ESP_CONSOLE_SECONDARY_USB_SERIAL_JTAG is not set/' \
          -e '/^CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG_ENABLED=y/d' sdkconfig.bcd-s3-meatloaf
   ```

   Do not start from `sdkconfig.freenove-esp32-s3-wroom-1`: it puts the console on
   the native USB pins, so nothing would appear on the CH343P.

5. Build and flash: `./build.sh -e bcd-s3-meatloaf -cb`, then upload the filesystem once.

The upstream-friendly route is a pull request to idolpx/meatloaf with these
three changes.

## Hardware notes that matter to the firmware

| Function | GPIO | Notes |
|---|---|---|
| IEC ATN in / out | 4 / 19 | in via 74LVC3G17 Schmitt buffer, not inverted; out via BSS138W N-MOSFET, **inverted** open-drain |
| IEC CLK in / out | 5 / 16 | same |
| IEC DATA in / out | 6 / 17 | same |
| IEC SRQ in / out | 7 / 46 | same |
| IEC RESET in / out | 15 / 45 | same |
| microSD CLK/CMD/D0-D3 | 12/11/13/14/9/10 | 4-bit SDMMC, 10k pull-ups |
| microSD card detect | 20 | low = card present |
| Parallel D0-D7 | 1,2,42,41,40,39,38,21 | BSS138W MOSFET shifters to 5V; 10k pull-ups on both sides |
| Parallel PC2 / PA2 / FLAG2 | 47 / 48 / 3 | BSS138W MOSFET shifters; 10k pull-ups on both sides |
| LED WiFi / Bus | 18 / 8 | active low |
| Button A | 0 | BOOT |

- `IEC_SPLIT_LINES`, `IEC_INVERTED_LINES`, `IEC_SPLIT_ATN`, `IEC_SPLIT_SRQ` and
  `IEC_SPLIT_RESET` must all be set (the pinmap does it).
- ATN has an output driver (GPIO19, a fifth BSS138W MOSFET), so Meatloaf can act
  as bus controller (IECHost): the console's `iec scan` finds real drives on the
  bus and turns off any virtual drive that uses the same number.
- The IEC output-driver inputs have 10k pull-downs: while the ESP32 boots or is
  held in reset the bus is released. GPIO45/46 are strapping pins and expect
  exactly that (low at reset).
- GPIO35/36/37 are used by the module's octal PSRAM and are not connected.

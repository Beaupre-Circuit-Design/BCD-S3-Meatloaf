# Meatloaf firmware for BCD-S3-Meatloaf

Meatloaf supports this board upstream since
[idolpx/meatloaf#91](https://github.com/idolpx/meatloaf/pull/91). The firmware
is the `firmware/meatloaf` submodule (upstream:
https://github.com/idolpx/meatloaf), and the board support is part of it:

- pinmap: `include/pinmap/bcd-s3-meatloaf.h`
- PlatformIO environment: `bcd-s3-meatloaf` in `platformio.ini.sample`
- ESP-IDF config: `sdkconfig.bcd-s3-meatloaf` (console on UART0, GPIO43/44, the
  CH343P; secondary USB-Serial-JTAG console off, because GPIO19/20 are the BUS
  LED and the card detect)

## Build and flash

```sh
cd firmware/meatloaf
cp platformio.ini.sample platformio.ini   # first time only
./build.sh -e bcd-s3-meatloaf -cb
```

In `platformio.ini`, uncomment the board's line in the `[meatloaf]` section
before the first build:

```ini
environment = bcd-s3-meatloaf
```

PlatformIO stops with `No option 'environment' in section: 'meatloaf'` if no
environment is set there, even with `-e bcd-s3-meatloaf`.

Then upload the filesystem once. Flash through the USB-C port (CH343P); the
board has auto-reset into the bootloader.

## Hardware notes that matter to the firmware

| Function | GPIO | Notes |
|---|---|---|
| IEC ATN in / out | 7 / 18 | in via 74LVC3G17 Schmitt buffer, not inverted; out via BSS138W N-MOSFET, **inverted** open-drain |
| IEC CLK in / out | 4 / 17 | same |
| IEC DATA in / out | 6 / 16 | same |
| IEC SRQ in / out | 15 / 45 | same |
| IEC RESET in / out | 5 / 46 | same |
| microSD CLK/CMD/D0-D3 | 10/11/9/3/13/12 | 4-bit SDMMC, 10k pull-ups |
| microSD card detect | 20 | low = card present |
| Parallel D0-D7 | 1,2,42,41,40,39,38,48 | BSS138W MOSFET shifters to 5V; 10k pull-ups on both sides |
| Parallel PC2 / PA2 / FLAG2 | 47 / 14 / 21 | BSS138W MOSFET shifters; 10k pull-ups on both sides |
| LED WiFi / Bus | 8 / 19 | active low |
| Button A | 0 | BOOT |

- `IEC_SPLIT_LINES`, `IEC_INVERTED_LINES`, `IEC_SPLIT_ATN`, `IEC_SPLIT_SRQ` and
  `IEC_SPLIT_RESET` must all be set (the upstream pinmap does it).
- ATN has an output driver (GPIO18, a fifth BSS138W MOSFET), so Meatloaf can act
  as bus controller (IECHost): the console's `iec scan` finds real drives on the
  bus and turns off any virtual drive that uses the same number.
- The IEC output-driver inputs have 10k pull-downs: while the ESP32 boots or is
  held in reset the bus is released. GPIO45/46 are strapping pins and expect
  exactly that (low at reset).
- GPIO35/36/37 are used by the module's octal PSRAM and are not connected.

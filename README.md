# BCD-S3-Meatloaf

A standalone Commodore IEC drive built around an ESP32-S3, made to run the
[Meatloaf](https://github.com/idolpx/meatloaf) firmware. It plugs into the
serial bus of a C64 (or any IEC machine) through a DIN-6 socket, and serves
disk images from a microSD card or the network. A parallel cable to the user
port speeds up loading with Dolphin DOS or SpeedDOS.

Designed in KiCad 10 by Beaupré Circuit Design.

<p align="center">
  <img src="Images/BCD-S3-Meatloaf.png" alt="BCD-S3-Meatloaf, top view" width="300">
  <img src="Images/BCD-S3-Meatloaf_45.png" alt="BCD-S3-Meatloaf, 3/4 view of the connectors" width="300">
</p>

## Features

- **ESP32-S3-WROOM-1-N16R8**: 16 MB flash, 8 MB octal PSRAM, Wi-Fi.
- **IEC serial bus**: two DIN-6 sockets (IN and OUT), so the board can sit in a
  daisy chain. Every line is buffered and 5 V safe:
  - Bus to ESP32: 74LVC3G17 Schmitt-trigger buffers (5 V tolerant inputs).
  - ESP32 to bus: BSS138W N-MOSFET open-drain drivers (inverting) on ATN, CLK,
    DATA, SRQ and RESET. Driving ATN lets Meatloaf act as bus controller.
  - 10 kΩ pull-ups to +5 V and an SRV05-4 TVS array on the bus.
- **Parallel cable** to the C64 user port: 8 data lines plus PC2, FLAG2 and PA2,
  level-shifted with BSS138W MOSFETs.
- **microSD** slot in 4-bit SDMMC mode, with card detect.
- **USB-C** for power and console, through a CH343P USB-UART. Automatic
  programming: the DTR and RTS lines drive EN and GPIO0, so no button press is
  needed to flash.
- **RESET** and **BOOT** buttons, and five status LEDs.

## Connectors

### IEC IN / IEC OUT (J2, J3, DIN-6)

Both sockets are wired in parallel.

| Pin | Signal |
|---|---|
| 1 | SRQ |
| 2 | GND |
| 3 | ATN |
| 4 | CLK |
| 5 | DATA |
| 6 | RESET |
| Shield | GND |

### USER PORT (J1, 2×6 shrouded header, 2.54 mm)

The cable goes to the C64 user port.

| J1 pin | Signal | User port pin |
|---|---|---|
| 1–8 | D0–D7 (PB0–PB7) | C, D, E, F, H, J, K, L |
| 9 | PC2 | 8 |
| 10 | FLAG2 | B |
| 11 | PA2 | M |
| 12 | GND | 1, 12, A, N |

### USB-C (USB1)

5 V power in, and the serial console at 2 Mbit/s through the CH343P.

## LEDs and buttons

| Part | Name | Color | Function |
|---|---|---|---|
| D2 | PWR | Red | +3.3 V present |
| D3 | TX | Red | Serial data, ESP32 to USB |
| D4 | RX | Yellow | Serial data, USB to ESP32 |
| D5 | WiFi | Red | Wi-Fi status (GPIO8) |
| D6 | BUS | Yellow | IEC bus activity (GPIO19) |
| SW1 | RESET | | Resets the ESP32 (EN) |
| SW2 | BOOT | | GPIO0: download mode at reset, button A in Meatloaf |

## Power

- USB-C supplies +5 V. An AMS1117-3.3 regulator makes the +3.3 V rail.
- The IEC and parallel pull-ups run from a separate +5VP rail, fed through a
  1N5819WS Schottky diode. A powered C64 on the bus therefore cannot back-power
  the board.
- At reset, 10 kΩ pull-downs on the IEC output drivers keep the bus released.

## Firmware

The board needs the Meatloaf firmware with the board support in
[firmware/bcd-s3-meatloaf](firmware/bcd-s3-meatloaf/README.md): the pinmap,
the PlatformIO environment and the sdkconfig settings. That README also has
the full GPIO map.

Meatloaf itself is the [firmware/meatloaf](firmware/meatloaf) submodule:

```sh
git clone --recurse-submodules https://github.com/Beaupre-Circuit-Design/BCD-S3-Meatloaf.git
```

> **Note:** building with the parallel cable (`ENABLE_PARALLEL`) needs the fix
> in [idolpx/meatloaf#90](https://github.com/idolpx/meatloaf/pull/90) until it
> is merged.

## PCB

| | |
|---|---|
| Size | 100 × 64 mm |
| Layers | 4: F.Cu signal, In1 GND, In2 +3.3 V, B.Cu signal and GND |
| Thickness | 1.6 mm |
| Mounting | 4 × M3 holes |
| Design rules | JLCPCB 4-layer ([BCD-S3-Meatloaf.kicad_dru](BCD-S3-Meatloaf.kicad_dru)) |

### Assembly

Every SMD part has a JLCPCB/LCSC part number in its `JLCPCB` field, so the
board can be ordered with assembly.

These parts are not assembled by JLCPCB and are soldered by hand:

- U7: ESP32-S3-WROOM-1-N16R8 module. Its hand-solderable footprint has a
  plated hole beside each pin and a large hole under the ground pad.
- J2, J3: DIN-6 sockets (Switchcraft 61PC6F or Lumberg 0105-06).
- J1: 2×6 shrouded header, 2.54 mm.

### Production files

The [production](production) folder holds the files to order the board from
JLCPCB:

| File | Use |
|---|---|
| [production/gerber/](production/gerber) | Gerber and Excellon drill files (4 layers). Zip the folder and upload it as the PCB. |
| [BCD-S3-Meatloaf-BOM.csv](production/BCD-S3-Meatloaf-BOM.csv) | Bill of materials for SMT assembly (104 parts, LCSC numbers). |
| [BCD-S3-Meatloaf-CPL.csv](production/BCD-S3-Meatloaf-CPL.csv) | Pick-and-place file, top side only. |

The BOM and CPL leave out U7, J1, J2 and J3. Before you confirm the order,
check part orientation in JLCPCB's placement preview, especially U3, U4, U5,
U6, Q12, Q13, the diodes and the LEDs, and the position of USB1.

## Repository layout

| Path | Contents |
|---|---|
| `BCD-S3-Meatloaf.kicad_*` | KiCad project, schematic and PCB |
| `BCD-S3-Meatloaf.pretty/`, `DIN_45322.pretty/` | Project footprints and 3D models |
| `BCD-S3-Meatloaf.3dshapes/` | 3D models (USB-C, buttons) |
| `firmware/bcd-s3-meatloaf/` | Meatloaf board support |
| `firmware/meatloaf/` | Meatloaf firmware (submodule) |
| `Images/` | Board renders |
| `production/` | JLCPCB Gerber, drill, BOM and placement files |

## License

This hardware design is © Beaupré Circuit Design and released under the
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/)
license (CC BY-NC-SA 4.0). See [LICENSE](LICENSE).

You may share and adapt the design for non-commercial use, as long as you
credit Beaupré Circuit Design and release your changes under the same
license. Selling boards made from this design requires permission.

The Meatloaf firmware in `firmware/meatloaf` has its own license (GPL-3.0).

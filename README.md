NodeMCU DEVKIT
==============

A development kit for NodeMCU firmware, built around an ESP8266 Wi-Fi module.
Plug in a USB cable, flash it, and use it on a breadboard, just like Arduino.

This repository holds two versions:

| Folder | What it is |
|-|-|
| [`kicad/`](kicad) | **V1.1**, the current design: redrawn in KiCad 10 with USB-C |
| [`altium/`](altium) | **V1.0**, the original 2015 design in Altium Designer, unchanged, with its gerbers in [`altium/gerbers/`](altium/gerbers) |
| [`eagle/`](eagle) | The original Eagle library |
| [`Documents/`](Documents) | Datasheets and pin maps |

## V1.1 (KiCad, USB-C)

> **Not built or tested yet.** The design passes KiCad's electrical and design rule checks, but no board has been made. Print it 1:1 and check it against real parts before you order.

| Front | Back |
|-|-|
| ![Front](kicad/images/front.png) | ![Back](kicad/images/back.png) |

It is a drop-in for the V1.0 board: same 25.4 x 48.26 mm outline, same mounting holes, same two 15-pin headers 22.86 mm apart, same pin order.

### USB-C and PD chargers

- CC1 and CC2 each have their own 5.1 k resistor to ground (R15, R16). That is what lets a C-to-C cable or a USB PD charger switch its power on.
- The board always gets **5 V**. It has no PD controller, so it never asks for 9, 12, 15 or 20 V.
- The connector is USB 2.0 only.

### What changed from V1.0

| Part | V1.0 | V1.1 | Why |
|-|-|-|-|
| USB connector | Micro USB | USB-C (GCT USB4105) | Requested |
| USB protection | None | USBLC6-2SC6 surge protection and a 0.75 A resettable fuse | A USB-C source can push up to 3 A into a short |
| USB to serial | CP2102 | CP2102N, with a 22.1 k / 47.5 k divider on its VBUS pin and a 1 k reset pull-up | The CP2102 is not recommended for new designs. The driver stays the same |
| Regulator | NCP1117, 1.2 V dropout at 800 mA | LDL1117S33R, 0.35 V typical at 1.2 A, same footprint and pinout | V1.0 had almost no margin left on 5 V USB under load |
| Wi-Fi module | ESP-12E | ESP-12F | Current version, same pads |
| Diode D1 | SOD-323 | 1N5819HW in SOD-123 | Matches the README table and handles 1 A better |
| Auto-program transistors | 2 x S8050 | 1 dual MBT3904DW1, same circuit | Space |
| Deep sleep link | R10, 0 ohm, not fitted | Solder jumper JP1 on the back plus R10 at 470 ohm | See the faults below |

Two small changes to know about when you program the USB chip itself: the CP2102N does not support baud rate aliasing, and CP2102 configuration files do not work on it.

### Faults found in V1.0 and what V1.1 does about them

- **Too much capacitance on USB.** About 20 uF sat on the 5 V input. USB 2.0 allows 10 uF when plugging in. V1.1 has 5.8 uF.
- **Deep sleep resistor.** With the 0 ohm R10 fitted, pressing RST shorted GPIO16 straight to ground. V1.1 puts 470 ohm in the way.
- **No small capacitor at the ESP module's supply pin.** V1.1 has 100 nF and 10 uF beside it.
- **VBUS pin of the USB chip tied straight to 5 V.** The CP2102 datasheet asks for a resistor when the chip can be unpowered while USB is present. V1.1 has the divider.
- **Flash bus names.** The V1.0 schematic calls the module's CMD line `SPI_MOSI` and SD1 `SPI_INT`. V1.1 uses `SD_CMD`, `SD_D0`, `SD_D1` and `SD_CLK`, matching the header labels. The wiring is the same.

### Power

- **USB:** 5 V through the fuse and D1.
- **VIN pin:** 5 to 9 V. The regulator itself accepts up to 18 V, but it gets hot: it burns (VIN - 3.3 V) x current, and about 0.8 W is its limit on this small board at room temperature. At 9 V that is about 140 mA on average.
- D1 blocks current from VIN to the USB port, so a supply on VIN cannot feed back into your computer.

### Deep sleep

Bridge the **SLEEP** jumper on the back to let GPIO16 (D0) wake the chip. Leave it open otherwise.

### Files

| File | Use |
|-|-|
| [`kicad/nodemcu-devkit.kicad_pro`](kicad/nodemcu-devkit.kicad_pro) | Open this in KiCad 10 or newer. Symbols and footprints are in `kicad/lib` |
| [`kicad/production/schematic.pdf`](kicad/production/schematic.pdf) | Schematic |
| [`kicad/production/nodemcu-devkit-v1.1-gerbers.zip`](kicad/production/nodemcu-devkit-v1.1-gerbers.zip) | Gerber and drill files for the board maker (also unpacked in `gerbers/`) |
| [`kicad/production/bom.csv`](kicad/production/bom.csv) | Parts list |
| [`kicad/production/positions.csv`](kicad/production/positions.csv) | Placement file. Check each part's rotation in the assembler's preview |
| [`kicad/production/assembly-front.pdf`](kicad/production/assembly-front.pdf) | Where each part goes. Small parts have no label on the board itself |
| [`kicad/production/`](kicad/production) | Also holds the reports of both rule checks |
| [`kicad/original-v1.0/`](kicad/original-v1.0) | The earlier KiCad import of the V1.0 board |

Two layers, 1.6 mm, 1 oz copper, 0.2 mm tracks and gaps, 0.3 mm holes. All parts are on the front, 0402 and larger. The headers go in from below. The smallest labels on the back are 0.8 mm high and may print a little soft at the cheapest service.

![Schematic](kicad/images/schematic.png)

---

## V1.0 (original)

The text below is from the original NodeMCU team.

![DEVKIT](Documents/NodeMCU_DEVKIT_1.0.jpg)

It is an open hardware, with ESP-12-E core [32Mbits(4MBytes) flash version].

### How to flash
- - - - - -
UPDATE
New nodemcu-flasher is released.
Bug fixed. please use latest software and re-flash.
Enjoy.
https://github.com/nodemcu/nodemcu-flasher
- - - - - -
If always have problem, please use latest flash download tool from espressif.
http://bbs.espressif.com/viewtopic.php?f=5&t=433
Please use DIO mode and 32M flash size option, and flash latest firmware to 0x00000.
Before flashing firmware, please hold FLASH button, and press RST button once.
When our firmware download tool released, it will flash firmware automatically and needn't press any button.

### Pin map

![PIN MAP](Documents/NODEMCU_DEVKIT_V1.0_PINMAP.png)

It is designed by Altium Designer, and fully open–source. Now everyone can make their own NODEMCU.


### Designator & Parameter (original V1.0 board)

|Designator|Parameter|
|-|-|
|C1,C4,C6 |100nF (104) ±10% 16V|
|C2 |100uF(107) ±10% 6.3V Case B 3528|
|C3,C5,C8 |10uF(106) ±20% 10V |
|C7|10uF(106) ±10% 25V|
|D1|SOD-123 40V,1A,VF=0.45V@1A|
|LED1|1.6x0.8x0.6 Iv= 35~65mcd @IF=5mA ESD:1000V |
|R1,R2,R3,R4,R5,R7,R8|12KΩ (1202) ±1% 0.0625W [50V TYP] [100V MAX] T.C.R ±100|
|R6,R9,R11,R12|470Ω (4700) ±1% 0.0625W [50V TYP] [100V MAX] T.C.R ±100|
|R10(Do not install)|0Ω (0R00) ±1% 0.0625W [50V TYP] [100V MAX] T.C.R ±100|
|R13|220kΩ (2203) ±1% 0.0625W [50V TYP] [100V MAX] T.C.R ±100|
|R14|100kΩ (1003) ±1% 0.0625W [50V TYP] [100V MAX] T.C.R ±100|

## Credits and licence

Original design by the [NodeMCU team](https://github.com/nodemcu/nodemcu-devkit-v1.0), MIT licence (see [LICENSE](LICENSE)). V1.1 is based on it and uses the same licence.

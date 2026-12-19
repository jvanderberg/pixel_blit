# pixel_blit

A 32-channel addressable LED controller based on the Raspberry Pi RP2350B microcontroller.

![Pixel Blit v4.0, 3D render](docs/images/pixel_blit_3d.png)

<details>
<summary>Top view</summary>

![Pixel Blit v4.0, top view](docs/images/pixel_blit_top.png)

</details>

> **Status:** the images show v4.0. This branch (`v5`) is the next revision:
> Wi-Fi instead of LVDS, four independent 5-24 V power zones, a new power
> supply and an on-board status LED and button. It is designed but not yet
> built; bring-up and firmware come after prototyping the RM2 module and
> receiving boards. Design notes, part choices and as-built values are in
> [docs/next-revision.md](docs/next-revision.md).

> **v5.0 release on hold.** The qualification target is 12–24 V. Current
> limits are provisional. The 1.35 V overclock supply exceeds the RP2350
> absolute maximum. See [production checks and open risks](docs/production-v5.md).

## Overview

The pixel_blit drives up to 32 strings of addressable LEDs from one board. The
outputs are split into four power zones, each with its own supply input, so
5 V, 12 V and 24 V pixels can run from the same controller. Shows play from a
microSD card; the board is set up and controlled over Wi-Fi, USB or an IR
remote.

## Key Specifications

- **Microcontroller**: Raspberry Pi RP2350B (QFN-80)
  - Dual Cortex-M33 cores @ 150 MHz
  - 12 PIO state machines for LED timing
  - USB Full Speed (12 Mbps)

- **Output Channels**: 32 independent LED string outputs
  - 3.3 V to 5 V level shifting (4× SN74LVC8T245)
  - 150 Ω series resistor on every data line. Sustained shorts can damage the board.
  - 3 A / 30 V resettable fuse (PTC) on every port. The 2 A per port and
    16 A per input targets include thermal constraints and await testing.
  - Screw terminals (3.5 mm pitch): power, data, ground

- **Power Zones**: 4 zones of 8 outputs each
  - One input per zone, **5-24 V DC**
  - 20 A blade fuse, reverse-polarity ideal diode (LM74700 + 60 V FET) and 26 V TVS on each input
  - A blown-fuse LED beside each fuse
  - Silkscreen key with a write-in voltage box per zone
  - Current, voltage and power monitor per zone (INA226 on a 2 mΩ shunt, I²C)

- **Memory**:
  - 16 MB QSPI flash (W25Q128JV)
  - 8 MB QSPI PSRAM (APS6404L), on the flash bus
  - microSD card slot for shows and settings

- **Wireless**: Raspberry Pi RM2 module (CYW43439, 2.4 GHz Wi-Fi and Bluetooth)

- **User Interface**:
  - Common-cathode RGB status LED
  - Play button, plus Boot and Reset buttons
  - IR receiver jack with a polarity switch
  - USB-C

## Power

```
Zone inputs 1-4 (5-24 V each)
  → 20 A blade fuse → LM74700 ideal diode (blocks a reversed supply) → zone rail VZ1-VZ4
       (SMBJ26A TVS on the rail) → 8 ports, each through a 3 A PTC
  → SS34 diodes (OR of all four zones) → VIN_SYS
       → TPS552872 buck-boost (4.5-28 V in) → 5.2 V → B5819W → +5 V (level shifters)
       → TPS62A02A buck → 3.3 V (MCU, flash, PSRAM, Wi-Fi, SD)
       → LW31135N11E LDO (U51) → 1.35 V core (RP2350B internal regulator unused)
```

Run a separate supply and return pair to each zone. Avoid daisy-chaining inputs.
The logic supply runs from whichever zones are powered, so any one input is
enough to run the board. USB can power the logic alone. A 5-pin header (VIN
through a 1.5 A PTC, GND, 5 V, GND, 3.3 V) allows external supplies; see the
notes on the schematic before using it.

## Signal Path

```
RP2350B GPIO (3.3 V)
  → SN74LVC8T245 level shifter (4× 8-channel)
  → 150 Ω series resistor
  → screw terminal
  → LED string
```

24 V pixels still take 5 V logic data.

## Pin Map

| GPIO | Function |
|---|---|
| 0-31 | LED strings (firmware maps string numbers to GPIOs) |
| 32-35 | RM2 Wi-Fi (power, chip select, data, clock) |
| 36-39 | microSD (SPI) |
| 40 | Play button (to GND, internal pull-up) |
| 41, 43, 45 | Status LED blue, red, green |
| 42 | IR receiver |
| 44, 46 | Zone monitor I²C (SDA, SCL) |
| 47 | PSRAM chip select (XIP_CS1) |

Strings are numbered by zone on the silkscreen: zone 1 is S0-S7, zone 2 S8-S15,
zone 3 S16-S23, zone 4 S24-S31.

## Board Details

- **PCB size**: 197.5 mm × 122.1 mm
- **Layers**: 4 (signal / GND / GND with a local 3.3 V area / signal and GND)
- **Assembly**: all parts on the top side
- **Connectors**:
  - 32× DB301V 3.5 mm screw terminals (LED outputs)
  - 4× DBT50G 9.5 mm screw terminals (zone power inputs)
  - 4× XF-507P blade fuse holders
  - USB-C, microSD, IR jack, hand-fit SWD header (J37), power override header

## Component Summary

| Type | Count | Notes |
|------|-------|-------|
| Resistors | 87 | 150 Ω data-line resistors, USB termination, regulator feedback, LED resistors, zone shunts and sense resistors |
| Capacitors | 70 | Decoupling, regulator input and output, ideal-diode charge pumps |
| Fuses | 37 | 32 port PTCs, 1 expansion-header PTC, 4 blade fuse holders |
| ICs and modules | 19 | MCU, flash, PSRAM, RM2, 4 level shifters, 3 regulators (incl. the 1.35 V core LDO), 4 ideal-diode controllers, 4 INA226 zone monitors |
| MOSFETs | 4 | BSC014N06NS, one per zone input (ideal diode) |
| Diodes and LEDs | 52 | 32 data-line TVS, zone TVS, OR diodes, IR clamp, USB protection, status and fuse LEDs |
| Terminal blocks | 36 | 32 LED outputs, 4 zone inputs |
| Buttons and switches | 4 | Play, Boot, Reset, IR polarity |

## File Structure

```
pixel_blit/
├── pixel_blit.kicad_pcb      # PCB layout
├── pixel_blit.kicad_sch      # Top-level schematic: MCU, flash, PSRAM, USB, status LED, buttons
├── Power.kicad_sch           # Zone inputs and ideal diodes, buck-boost, 3.3 V buck, fuse LEDs
├── output.kicad_sch          # Level shifters, series resistors, PTCs, terminals
├── wireless.kicad_sch        # RM2 Wi-Fi module
├── peripherals.kicad_sch     # microSD, IR receiver
├── PixelBlit.kicad_sym/.pretty, JLCImport.kicad_sym/.pretty  # Project libraries
├── docs/                     # Design notes (next-revision.md) and images
└── production/               # Manufacturing outputs
```

## Use Cases

- Architectural lighting installations
- Stage and entertainment lighting
- Large-scale pixel displays
- Holiday and decorative lighting
- Interactive art installations

## License

MIT License

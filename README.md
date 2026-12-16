# Hall + Accelerometer Sensor Board (TLM-BLADE-01)

![3D view of the board in Altium](docs/images/board-3d-top.png)

*3D view from Altium Designer, top side. The board has not been tested yet.*

A sensor board that reads wheel speed from a Hall sensor and acceleration from a 3-axis accelerometer, and gives both to a Linux computer over one USB cable. It is made for the telemetry system of uOttawa Supermileage's car, where its project name is **TLM-BLADE-01**.

**Status: second version, layout complete, 0 design rule violations (checked on 16 December 2026). Not tested.** Everything below describes the design and its expected behaviour, not measured results.

## Who did what

This is team work.

- **First version, by me (November to early December 2026):** the schematic, the parts, the layout and the routing, reviewed by the club's electrical lead and another member. The files are in [`hardware/first-version`](hardware/first-version).
- **Second version, by the club's electrical lead (12 December 2026):** he reworked my design into TLM-BLADE-01. He split the schematic into three sheets, replaced the supply jumper with a power switch, moved the accelerometer off the board and made a new layout.

Both our names are on the back of the board.

## How it works

The board is built around Adafruit's MCP2221A breakout (U2). It turns one USB port into I2C and four GPIO pins, so the computer reads the accelerometer over I2C and the Hall signal on a GPIO, with no firmware on the board.

| Block | What it does |
| --- | --- |
| Power input | The car's 5 V comes in on a JST PH connector (J2) or a screw terminal (J1). An SMBJ5.0A TVS diode, a 10 µF electrolytic and a 100 nF ceramic capacitor protect and filter it. |
| Power switch | A TPS22918 load switch (U1) feeds the sensors. Pulling `!RST` low turns the 5 V off, so the computer side can restart the sensors without unplugging anything. |
| Hall sensor input | The sensor plugs into a 3-pin Molex Mini-Fit connector (J4). Its output goes through 10 kΩ in series and 20 kΩ to GND (5 V × 20 / 30 ≈ 3.3 V), a 100 nF capacitor, and a BAT54S pair that clamps the pin between GND and 3.3 V. |
| Accelerometer | An Adafruit MSA311, taped to the frame of the car and wired to a QWIIC breakout (J6). A 6-pin socket (J5) can still hold the module on the board. |
| LEDs | One shows the switched 5 V. The other is driven by GP0 and controlled by software. |
| Test header | A 10-pin right-angle header (J3) with the main signals, each one named on the silkscreen. |

The USB 5 V does not power anything else on the board. The car's supply and the computer's USB port never share a net.

## What changed between the two versions

| | First version | TLM-BLADE-01 |
| --- | --- | --- |
| Schematic | One sheet | Three sheets: power, sensors, controller and test points |
| 5 V for the sensors | Jumper: car or USB | Load switch on the car's 5 V, controlled by `!RST` |
| Accelerometer | On the board | On the car's frame, by QWIIC cable |
| Resistors and ceramic capacitors | 0603 | 0805, easier to solder by hand |
| 5 V tracks | 0.5 mm | 1 mm |
| Hall connector | Bottom side | Top side |
| Mounting holes | Four, plated | Two, not plated |

The accelerometer moved because a review pointed out that a board clipped on a DIN rail can vibrate and spoil the readings.

## Schematic

PDF, three pages: [`docs/schematic.pdf`](docs/schematic.pdf)

**Power**

![Power sheet](docs/images/schematic-power.png)

**Sensors**

![Sensor sheet](docs/images/schematic-sensor.png)

**Controller and test points**

![Controller and test points sheet](docs/images/schematic-controller.png)

## Layout

| Top layer | Bottom layer |
| --- | --- |
| ![Top layer](docs/images/pcb-top.png) | ![Bottom layer](docs/images/pcb-bottom.png) |

- 100 × 100 mm, two layers, ground poured on both.
- 24 components, 8 vias.
- Design rule check with JLCPCB's rules: 0 violations. Report: [`docs/drc-report.txt`](docs/drc-report.txt).

## Open points

- **I2C voltage.** The MSA311 breakout pulls SDA and SCL up to its own supply, which is 5 V in this version. The MCP2221A accepts at most its supply plus 0.3 V on those pins. At 3.3 V, the lines would sit at about 3.9 V by calculation, over the 3.6 V limit. Powering J5 and J6 from 3.3 V would solve it. To settle before ordering.
- **Manufacturing files.** The Gerber files have to be generated again from the latest layout.

## What I learned

- **Read the module's schematic, not only the chip's datasheet.** The MCP2221A breakout ties its 5 V pin straight to USB power, and the MSA311 breakout has pull-ups to its supply. Neither shows in the chip's datasheet.
- **Match the input to the pin.** The Hall sensor runs on 5 V and the MCP2221A reads 3.3 V, so the signal needs a divider, a filter and a clamp.
- **A design rule check does not check the circuit.** It shows 0 violations on this version, and the I2C voltage is still a problem.
- **Where a sensor sits matters as much as how it is wired.**

## Expected behaviour (not tested yet)

| Test | Expected |
| --- | --- |
| Car 5 V connected | POWER LED on |
| `!RST` pulled low | POWER LED off, sensors off |
| USB connected | MCP2221A seen by the computer |
| I2C scan, with both supplies on | MSA311 answers at 0x62 |
| Wheel turns | Pulses on GP1 |
| Software command | STATUS LED on GP0 turns on |

## Repository contents

```
hardware/TLM-BLADE-01/    Current version: three schematic sheets and the PCB (Altium)
hardware/first-version/   My first version: one schematic sheet and the PCB (Altium)
docs/                     Schematic PDF, DRC report and images of the current version
docs/first-version/       The same for the first version
```

The parts come from the club's Altium 365 library, so some parameters may not resolve outside the club workspace.

## Context

Made by the electrical team of uOttawa Supermileage for the club's telemetry system. Shared with the club's agreement.

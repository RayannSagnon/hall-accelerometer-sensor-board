# Hall + Accelerometer Sensor Board

![3D view of the board in Altium](docs/images/board-3d-top.png)

*3D view from Altium Designer, top side. The board has not been fabricated yet.*

A sensor board that reads wheel speed from a Hall sensor and acceleration from a 3-axis accelerometer, and gives both to a Linux computer over one USB cable. I designed it for the telemetry system of uOttawa Supermileage's car.

**Status: layout complete, design rule check at 0 violations against JLCPCB's rules (1 Dec 2026). Not fabricated or tested.** Everything below describes the design and its expected behaviour, not measured results.

## How it works

The board is built around Adafruit's MCP2221A breakout. The MCP2221A turns one USB port into I2C and four GPIO pins, so the computer reads the accelerometer over I2C and the Hall signal on a GPIO, with no firmware on the board.

| Block | What it does |
| --- | --- |
| Power input | The car's 5 V comes in on a 2-pin terminal (J3). It goes through an SMBJ5.0A TVS diode, a 10 µF electrolytic and a 100 nF ceramic capacitor. A green LED shows the rail is live. |
| 5 V selection | A 3-pin jumper (J1) picks the 5 V that powers the Hall sensor: the car's 5 V or the USB 5 V. The two supplies never share a net, so the car cannot push current back into the computer's USB port. |
| Hall sensor input | The sensor plugs into a 3-pin Molex Mini-Fit connector (J4). Its 5 V output goes through 10 kΩ in series and 20 kΩ to GND (5 V × 20 / 30 ≈ 3.3 V), a 100 nF filter capacitor, and a BAT54S pair that clamps the pin between GND and 3.3 V before it reaches GP1. |
| Accelerometer | An Adafruit MSA311 module plugs into a 6-pin socket (J5) and talks over I2C. It runs from the breakout's 3.3 V regulator. |
| Status | GP0 drives a status LED the software can switch on. A second LED shows the 3.3 V rail. |
| Reset | The MCP2221A reset line comes out on a 3-pin JST PH connector (J2), next to the car's 5 V and GND. |
| Test header | A 10-pin right-angle header (J6) brings the key signals to one place for probing: GND, 5 V, 3.3 V, the raw Hall signal, the scaled Hall signal, SDA, SCL and reset. Pins 9 and 10 are not connected. Each pin is labelled on the silkscreen. |

## Schematic

![Schematic](docs/images/schematic.png)

One sheet, split into titled blocks: power input, Hall sensor input, MCP2221A and MSA311, test points, mounting holes. PDF: [`docs/schematic.pdf`](docs/schematic.pdf).

## Layout

| Top layer | Bottom layer |
| --- | --- |
| ![Top layer](docs/images/pcb-top.png) | ![Bottom layer](docs/images/pcb-bottom.png) |

- 100 × 100 mm, two layers, the club's standard outline with four M3 holes, so it mounts on the car's DIN rail like the other boards.
- Ground poured on both layers.
- The Hall sensor connector (J4) sits on the bottom side.
- Silkscreen: a name for every J6 pin, an arrow and a pin-1 mark for the MSA311 socket, and the pin names of the MCP2221A breakout.
- Design rule check on 1 Dec 2026 with JLCPCB's rules: 0 violations. Report: [`docs/drc-report.txt`](docs/drc-report.txt).

## What I learned

- **Read the module's datasheet, not only the chip's.** The MCP2221A breakout ties its 5 V pin straight to USB power, with no diode. That is why the car's 5 V and the USB 5 V stay on separate nets with a jumper between them.
- **Match the input to the pin.** The Hall sensor runs on 5 V and the MCP2221A reads 3.3 V, so the signal needed a divider, a filter and a clamp.
- **A review makes the board easier to build.** The club's electrical lead reviewed the schematic and the layout. The changes made it simpler to assemble and to test: one test header for every key signal, standard connectors, and the reset line brought out.
- **The autorouter is not the end.** I removed its output and routed the board myself, because it routed ground as thin tracks and broke the copper ring at the board edge.

## Expected behaviour (not tested yet)

| Test | Expected |
| --- | --- |
| Car 5 V connected | 5 V LED on |
| USB connected | 3.3 V LED on, MCP2221A seen by the computer |
| I2C scan | MSA311 answers at 0x62 |
| Wheel turns | One pulse per magnet pass on GP1 |
| Software command | Status LED on GP0 turns on |

## Repository contents

```
hardware/   Altium schematic (Hall_Accelerometer.SchDoc) and PCB (Hall_Accelerometer_STD.PcbDoc)
docs/       DRC report and images
```

The parts come from the club's Altium 365 library, so some parameters may not resolve outside the club workspace. The images and the DRC report can be read without Altium.

## What comes next

1. Generate the Gerber, drill and BOM files.
2. Order the board and solder it.
3. Bench test with the Hall sensor and the accelerometer, then update this README with measured results.

## Context

Designed by Rayann Sagnon, electrical team member at uOttawa Supermileage, for the club's telemetry system, and reviewed by the club's electrical lead. Shared with the club's agreement.

# Grid & Generator Power Monitor

An STM32F030C8T6 board for monitoring three phases at each of three points in a power system. Separate inputs for the generator, grid and changeover let the controller distinguish source availability from the state at the changeover point.

![Perspective view of the board with nine repeated detector channels and the controller footprint on the right](Documentation/images/pcb-perspective.png)

*KiCad render of PCB1.PcbDoc. The source includes 3D bodies for 15 of 158 placements. Exposed pads can represent components without models.*

**Hardware under review.** Firmware is planned. Outage timing, alarm behavior and display logic remain undefined. The relay connects to a siren output. Automatic power transfer is outside the documented function of this board.

## Explore the design

- [Hardware guide](Documentation/README.md) · signal paths, connector tables and open checks
- [Schematic drawings](Documentation/README.md#schematics) · [PCB views and copper layers](Documentation/README.md#pcb-views)
- [Altium project](Hardware/PowerOutage.PrjPcb) · open in Altium Designer and start with [main.SchDoc](Hardware/main.SchDoc)
- [Phase detector](Hardware/phase_detection.SchDoc) · child sheet reused nine times
- [PCB layout](Hardware/PCB1.PcbDoc) and [saved rules](Hardware/PCB%20RULES/PCB1.RUL)
- [Libraries](Libraries/) and [firmware](Firmware/) · planned additions

The project retains references to external libraries and generated reports. Expect missing references until the libraries are linked and the reports regenerated.

> **Safety** — The phase inputs involve hazardous voltages. A regulator failed on the prototype at power-up. Keep the failed board disconnected pending inspection. See the [hardware review log](Documentation/Hardware-Review.md) and [release checks](Documentation/README.md#open-checks).

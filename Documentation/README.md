# Hardware guide

[Project overview](../README.md) · [Main sheet](../Hardware/main.SchDoc) · [Detector sheet](../Hardware/phase_detection.SchDoc) · [PCB](../Hardware/PCB1.PcbDoc)

## Signal flow

```mermaid
flowchart LR
  G["Generator · 3 phases"] --> A["Detectors 1–3"]
  U["Grid · 3 phases"] --> B["Detectors 4–6"]
  X["Changeover · 3 phases"] --> C["Detectors 7–9"]
  A --> M["IC4 · STM32F030C8T6"]
  B --> M
  C --> M
  M --> L["Lamp drivers"]
  M --> S["Buzzer and siren relay"]
  M <--> D["LCD header"]
  K["Switch header"] --> M
```

Each detector supplies a separate logic signal. A future program can compare the three groups phase by phase. The hardware alone does not establish how long a signal must disappear to count as an outage, or how a restored phase should clear an alarm.

## Schematics

Open the [main schematic](images/main.svg) at full size to read the pin labels. The nine detector instances run down the left edge. The power supply is at the top, and IC4 and the SWD header are at the lower right.

[![Main schematic with the input connector and detector sheets at left, power stages above and controller at lower right](images/main.svg)](images/main.svg)

The drawings use the symbol geometry, wires and labels stored in the Altium sheets. Some labels have moved for readability. Sheet borders, title blocks and editor annotations are omitted.

## Phase inputs

The table follows PCB pad numbers. Read each row left to right in phase order P1, P2, P3. The return column identifies a shared detector input net within each group. It does not establish a neutral or earth connection.

| Group | C10 phase pads | C10 return | Sheet instances | IC4 physical pins | Logic nets |
|---|---|---|---|---|---|
| Generator | 1, 2, 3 | 4 | PhaseDetect1–3 | 13, 14, 15 | `gen_p1`–`gen_p3` |
| Grid | 5, 6, 7 | 8 | PhaseDetect4–6 | 16, 17, 18 | `grid_p1`–`grid_p3` |
| Changeover | 9, 10, 11 | 12 | PhaseDetect7–9 | 19, 20, 21 | `changeover_p1`–`changeover_p3` |

### Inside one detector

[![One LTV814S detector with the Phase and Null inputs on the left and the logic output on the right](images/phase_detection.svg)](images/phase_detection.svg)

```mermaid
flowchart LR
  subgraph Input
    P[Phase] --> F[F2] --> R["r8 + r9 · 2 × 78.7 kΩ"] --> O["LTV814S input"] --> N[Return]
    P --- V["RV1 · 14D391K"] --- N
  end
  subgraph Logic
    S["3.3 V"] --> T["Phototransistor"] --> Q["Phase signal to IC4"]
    Q --- RC["r20 and C19 to ground"]
    Q --- LED["r19 and LED1 to ground"]
  end
  O -. optical coupling .-> T
```

For PhaseDetect1, F2 feeds two series resistors totaling 157.4 kΩ. RV1 spans the incoming pair upstream of F2. The LTV814S phototransistor sources the sense node from the 3.3 V rail. The node has a 523 kΩ pull-down, a 100 nF capacitor and an LED branch with a resistor marked 88.7 Ω. LED1's visible color field says red while its PCB value says blue. Verify the fitted part, waveform and logic margins before choosing firmware thresholds. Optical coupling alone does not establish board-level isolation compliance.

## Controller interfaces

All IC4 numbers below refer to package pins. Connector lists start at pad 1.

| Function | IC4 pins | PCB connection |
|---|---|---|
| LCD | 35, 36 | C_LCD carries 5 V, GND, 3.3 V, SCL, SDA. Verify display logic levels separately. |
| Switches | 41, 40, 39, 38 | C_SW carries sw3_n, sw2_n, sw1_n, Error_RESET, GND. Error_RESET is distinct from MCU reset on pin 7. |
| Serial | 31, 30 | P4 pads 1 and 2 respectively, GND on pad 3. Confirm alternate functions before assigning TX and RX. |
| Debug | 34, 37 | h_stmSW1 pad 2 is SWDIO and pad 6 is SWCLK. Pads 3 and 4 are GND. Check P5 before applying debugger power. |
| Local buzzer | 22 | STM_BUZZER drives T2 through R11. T2 switches the low side of B1 on the 5 V rail. |
| Siren | 28 | relay_sig drives T1 through r10. KR1 switches battery positive to C3_Siren pads 2 and 4 through its normally open contact. Pads 1 and 3 are GND. |
| Indicators | 25, 26, 27 | grid_signal, changeover_signal, gen_signal respectively. See the [lamp driver mapping](Hardware-Review.md#hw-03-grid-and-changeover-indicators) before assigning firmware outputs. |

## Power distribution

- **Adapter and battery.** J1 is labeled 12 V / 2 A. It feeds IC3, labeled as a 12 V to 14 V step-up module. Its positive output reaches the battery connector through SD1. F1 connects the battery connector to the battery-positive net.
- **Distribution.** PS1 exposes battery positive and the input node shared by D2 and IC2. D2 feeds the 12 V lamp-driver rail. The LM2596S-5V stage supplies the 5 V rail.
- **Logic.** VR1 is labeled LD1086DT33. The intended 3.3 V path includes ferrite bead FB1. Check VR1 pad numbering before relying on this supply.

## PCB views

[Perspective view](images/pcb-perspective.png) · Select any image below for the full-size view.

| Top side | Underside |
|---|---|
| [![Top of the board with the power jack at upper left](images/pcb-top.png)](images/pcb-top.png) | [![Underside with the regulator footprints at upper left](images/pcb-bottom.png)](images/pcb-bottom.png) |

KiCad 9 rendered the 15 component bodies embedded in the board file. The remaining placements show pads and available outlines. The underside render looks directly at the back of the board.

| Top copper | Bottom copper |
|---|---|
| [![Top copper traces, pads and pours in red](images/routing-top.svg)](images/routing-top.svg) | [![Bottom copper traces, pads and pours in blue](images/routing-bottom.svg)](images/routing-bottom.svg) |

Both copper plots look down from the top of the board. The bottom plot uses the same orientation so you can compare vias and mounting holes directly across layers.

## Open checks

The [hardware review log](Hardware-Review.md) tracks the prototype regulator failure, battery current limiting and indicator mapping.

Before release, reconnect the custom libraries, compile the hierarchy, compare schematic and PCB, and run fresh ERC and DRC. Review isolation distances, fuse coordination, surge ratings and resistor dissipation against the intended installation. The archived April 2026 check predates the December PCB revision.

## Reading the evidence

The KiCad import matches the source counts for 158 footprints, 436 pads, 73 vias, 724 top tracks, 479 bottom tracks and one top copper arc. The importer reported layer-mapping warnings. Counts alone cannot confirm connectivity, clearances or electrical performance. Use the original Altium documents for engineering review and fabrication checks.

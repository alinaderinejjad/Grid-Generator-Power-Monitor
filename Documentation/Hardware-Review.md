# Hardware review log

[Hardware guide](README.md) · [Main schematic](../Hardware/main.SchDoc) · [PCB layout](../Hardware/PCB1.PcbDoc)

All items are open. Start with HW-01, HW-02 and HW-04 before further power or charging tests. Record the board revision, evidence and relevant commit when closing each item.

## HW-01 Regulator failure on power-up

**Prototype observation.** The builder reported that a voltage regulator burned out when power was applied. The cause remains unknown. Keep the failed prototype disconnected from all power sources, including the battery, pending inspection.

**Footprint evidence.** The [main schematic](images/main.svg) and [underside layout](images/pcb-bottom.png) use custom numbering for VR1, labeled LD1086DT33. With the board viewed from below and the tab on the left, the PCB records give the following mapping.

| Custom pad | Physical land | PCB net | Expected fixed LD1086 connection |
|---|---|---|---|
| 1 | Large tab, 5 × 8 mm | `NetC2_1` to FB1 | Output, tab / device pin 2 |
| 2 | Lower small land | GND | Ground, device pin 1 |
| 3 | Upper small land | 5 V | Input, device pin 3 |

The geometry appears consistent with the fixed-output DPAK pinout despite different pad numbers. Swapping pads 1 and 2 based on their numbers alone could introduce a fault.

- [ ] Identify the failed component on the assembled board. Compare its marking, orientation, physical leads and tab with the exact package datasheet, symbol and footprint. Record the verified connections and failure cause if established.

## HW-02 Battery charge current limiting

**Design evidence.** The [main schematic](images/main.svg) calls for two 12 Ω, 3 W resistors and a 0.7 A fuse for the charging current. The PCB connects IC3 through SD1 directly to the positive battery connector pad. F1 connects that pad to the `battery +` rail. Charging current from SD1 to the battery can bypass F1. The F1 label specifies only a 5 × 20 mm holder.

**Earlier revisions.** Archived main sheet 131 mentions a 4.7 Ω, 5 W resistor and a 1 A fuse. These differ from the current notes. Neither set of values has been validated for the prototype. An earlier note in revision 23 about using a 12 V adapter appears reflected in J1, labeled 12 V / 2 A.

**Prototype recollection.** The builder may have mounted resistance off-board near the battery to reduce heat on the PCB. The actual placement, quantity and wiring remain unconfirmed.

- [ ] Check the battery assembly and harness. Document any external resistors, their ratings and connections, and verify charging current limits and heat dissipation for the actual battery and charger before charging.
- [ ] Trace the complete charging path through the battery harness. Confirm whether a separate fuse protects this path and verify its location, rating and fault protection before charging. A fuse alone does not regulate charging current.

## HW-03 Grid and changeover indicators

**PCB evidence.** The grid and changeover paths exchange names between IC4 and the lamp connector. The generator path provides a reference.

| IC4 pin | Signal | Driver path | Output net | Lamp connector pad |
|---|---|---|---|---|
| 25 | `grid_signal` | r18 → T5 | `changeover_signal_lamp` | 2 |
| 26 | `changeover_signal` | r17 → T4 | `grid_signal_lamp` | 3 |
| 27 | `gen_signal` | r13 → T3 | `gen_signal_lamp` | 4 |

Pad 1 is GND. The connector is labeled `C7_Onboard LED's`.

- [ ] Compare the PCB paths with the panel harness and lamp labels. Record whether the crossover is intentional and confirm the intended firmware mapping.

## HW-04 Protection on the 5 V rail

TVS1 is labeled SMBJ15CA across 5 V and GND. Its nominal reverse standoff is 15 V. C1 on the same rail is marked 220 µF, 6 V. A voltage above the capacitor rating can therefore remain below the TVS standoff voltage. This does not establish the cause of the prototype failure.

- [ ] Verify the fitted parts, the maximum voltage allowed by all loads, and the intended surge and overvoltage protection. Check the upstream regulator and the 5 V rail for damage.

## HW-05 Relay and lamp driver voltage

T1 has its collector on 5 V and its emitter connected to the KR1 coil. T3–T5 have collectors on the 12 V net and emitters connected to the lamp outputs. The bases are driven from the 3.3 V controller through resistors. With ordinary NPN transistors these paths act as emitter followers, so the load voltage is limited by the base drive even when the collector supply is higher.

- [ ] Confirm transistor types, pinouts, relay pickup voltage and lamp requirements. Check the available voltage and current at each load against its rating.

## HW-06 Component values and assembly labels

- [ ] Specify resistance and power ratings for R1, R2, R3, R4 and R6, currently marked `Res`. Give the 220 µF battery capacitor labeled `C *` a unique designator before generating a BOM.
- [ ] Resolve the conflicting LED color fields. LD1 has yellow in its color field and red in its comment. The repeated detector LED1 has red in its color field and blue in its comment. Confirm the actual LED and verify that the loaded detector output reaches both STM32 logic thresholds.
- [ ] Verify input fuse ratings, surge coordination, isolation distances and the voltage and dissipation ratings of r8 and r9 for the intended installation.

## HW-07 Layout checks before fabrication

KiCad 9.0.2 reported 60 errors and zero unconnected items on an import of the supplied PCB. The importer issued layer mapping warnings. KiCad used its own constraints, so these results are a checklist for the native design. The archived Altium report predates the supplied PCB revision.

| KiCad finding | Count | Inspect in Altium |
|---|---:|---|
| Solder mask openings bridging adjacent pads | 44 | IC4 mask expansion and minimum mask web |
| Incomplete ground thermal reliefs | 6 | C_LCD, KR1, h_stmSW1, C_SW, D1 and r5 |
| Insufficient annular ring | 5 | HS 1–4 and J1 mounting hole, including plating intent |
| Copper near the board edge | 5 | Ground tracks, C8 and J1 |

- [ ] Compare the fabrication rules with the board manufacturer's limits. Run fresh Altium ERC and DRC, review waivers and record the results for the actual board revision.

## HW-08 Seven-segment display alignment

The builder reported that the seven-segment display sits in the wrong position for the existing enclosure. The required offset has yet to be measured.

- [ ] Measure the horizontal and vertical offset between the display and the enclosure window. Adjust the display mounting position, then test-fit the closed enclosure and confirm that all digits are fully visible.

## HW-09 STM32 bypass capacitor placement

The [main schematic](images/main.svg) calls for C8, C9 and C11 (100 nF each) to sit close to the corresponding STM32 supply pins. IC4 has three VDD pins (1, 24 and 48) and a separate VDDA pin (9) on the 3.3 V net.

- [ ] Check the placement and supply and ground paths for each capacitor against the STM32F030C8T6 datasheet. Verify the analog supply decoupling at pin 9 separately.

## HW-10 Switch debounce

The main sheet labels the switch filters as the debounce circuit. Each uses 100 kΩ and 100 nF, giving a nominal 10 ms pull-up time constant. The label describes the circuit's purpose. No switch failure was recorded on the sheet.

- [ ] Check SW1 (R16/C18), SW2 (R14/C16) and SW3 (R15/C17) for missed or repeated events on both press and release before deciding whether to add firmware filtering.

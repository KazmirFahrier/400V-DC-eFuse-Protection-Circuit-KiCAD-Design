# 400 V DC electronic fuse

> **DANGER: 400 V DC CAN KILL. THIS BOARD HAS NEVER BEEN BUILT OR TESTED.**
>
> - The control side (12 V, buttons, switches, header) is **NOT safely isolated** from the 400 V side: ceramic capacitors that are not safety parts bridge the barrier. Treat it as live; connect it to protective earth and also cover it with additional insulation.
> - **No current is a proven rating.** 100 A is the aim of the reference design, not a rating of this board.
> - After switching off, the board stays charged. Nothing on it discharges the capacitors quickly, and a dark LED proves nothing.
> - Only persons trained for high-voltage DC work may build, connect or measure it, and never alone.
> - Read [Safety](#safety) and [First power-up](#first-power-up) first.

A bidirectional electronic fuse for a 400 V DC line on a 90 mm x 150 mm board with 4 copper layers. It follows a reference design made for 100 A. No continuous current is proven for this board: see [Current and temperature](#current-and-temperature). It is not a certified fuse and does not replace one. KiCad 10 project with fabrication and assembly data.

**Status: design and fabrication data complete. Never built, never tested.** Every statement about function in this repository comes from calculation, datasheets and rule checks, not from measurement.

## Origin

**This is not an original design.** It is a KiCad capture of the Vishay reference design "eFUSE_400V", version V1.0 of 2022-03-27. The reference schematic and the reference layout are the two PDF files `EFUSE_400V_V1.0_SDT_2022-03-27.PDF` and `EFUSE_400V_V1.0_PCB_2022-03-27.PDF` in this repository. Circuit, component values, reference designators and the arrangement of the board follow the reference. The schematic and the board layout were drawn new in KiCad; some symbols and footprints come from the KiCad libraries, see [Opening the project](#opening-the-project). Twenty-three points differ, because a datasheet, a calculation, the insulation or the availability of a part required it. They are listed under [Deviations](#deviations-from-the-reference-design).

This project is not affiliated with or endorsed by Vishay.

## What it does

The board sits in the positive line between a DC source (`+HV_IN`) and a load (`+HV_OUT`).

| Terminal | Legend | Connect |
|---|---|---|
| ST3 | +HV_IN | Positive pole of the source |
| ST5 | +HV_OUT | Positive pole of the load |
| ST4 | HV- | Negative line. The board has only one terminal for it: join the negative cables of source and load outside the board and connect the joint to ST4. The load current then does not pass through ST4. Keep this connection short and as thick as the other power cables: it carries the current of D1, D3 and an input capacitor, and the fault current if one of them fails. It must never open while the source is on: ST4 would float, and the measurement and the suppressors would lose their reference |
| ST1 | R PRE  LIVE | 4 mm socket, only for an external pre-load resistor between ST1 and ST2. Never a source, a load or a meter |
| ST2 | R PRE  +HV_IN | As ST1. It carries the input voltage, but it is not the input terminal |

HV- is called "HV ground" or `GND_HV1` in the schematic. **It is not earth and not the ground of the 12 V side.** Never connect it to `GND`, `AGND` or the shield of a cable on the control side.

- **Switch.** Twelve 750 V SiC FETs, six for each direction, back to back. The switch blocks and conducts both ways.
- **Pre-load.** It works in one direction only: connect the source to `+HV_IN`. If the load side has its own voltage, a discharged input side is not pre-charged, and the inrush current is limited only by the trip. Before the main switch closes, the output is charged through a 3.3 kOhm resistor. The board checks the output voltage after 25 ms (more than 9.1 % of the input) and after 250 ms (more than 89.2 %). If a check fails, the start is aborted and the fault is latched.
- **Adjustable trip.** Two rotary switches set the trip current from 1 A to 99 A in steps of 1 A, for both directions: SW1 (x10 A) sets the tens, SW2 (x1 A) the units. Both are mounted turned by 180 degrees: their 0 points to the bottom edge of the board, so take care not to confuse 6 and 9. The scale on the board reads 1 to 99 A. The steps are resolution, not accuracy: the trimmers P1 to P3 must be set first, and 1 % of gain change in OC1 shifts the trip by about 3.3 A. A controller can set the trip through a DAC instead.
- **Hard limit.** Two comparators on the high-voltage side are set by calculation to about +330 A and -311 A. Positive current flows from `+HV_IN` to `+HV_OUT`. The peak current is higher and depends on the inductance.
- **Faults.** Pre-load short, pre-load capacitance, over-current and maximum over-current each have a latch and an LED. The OFF button clears them. "5 V OK" (LED3) shows only that the 5 V supply works; it stays lit with a latched fault. "FUSE ON" (LED5) shows the command to the switch, not its state.
- **Control without software.** The sequencer is discrete logic. A controller on the 14-pin header is optional; it can read voltages, currents, temperature and faults, and can switch the fuse on and off.

| | |
|---|---|
| Voltage | 400 V DC nominal. **Never above 430 V DC**, not even during charging, regeneration or load dump |
| Continuous current | Design aim 100 A, as in the reference. **Not a rating of this board**, see [Current and temperature](#current-and-temperature) |
| Trip current | Set point 1 A to 99 A in steps of 1 A, not calibrated as delivered. Hard limit about 330 A, calculated |
| Loss at 100 A, calculated | FETs and shunt: 19 W typical at 25 degC, 32 W with the FETs at 125 degC. Copper adds about 8 W, the terminals up to 20 W |
| Supply | 12.0 V to 12.6 V DC on ST6 (pin 2 positive, pins 1 and 3 ground), supply able to give 1 A, with a series diode (D25) against reversed polarity. **The 400 V terminals have no such protection.** D5 to D7 can conduct already at 12 V, and more with every tenth of a volt above it; 12.6 V is a rule that keeps the hottest of them at about 0.24 W (calculated). There is no overvoltage protection on this input. Do not use a 13.8 V, 15 V or 24 V supply; fit a 1 A fuse in this lead |
| Insulation | **Not safely isolated.** Distances are drawn for basic insulation at 450 V, but the coupling capacitors are not safety parts, see [Safety](#safety) |
| PCB | 90 mm x 150 mm, 4 layers, 70 um copper on every layer, 1.6 mm |

## Current and temperature

**This board has no current rating yet.** The reference design is made for 100 A, and that figure is the aim of the copper and of the FETs. All figures here are calculated, not measured. They come from a two-dimensional thermal model of the copper of this layout, for the bare board in the open. The terminals ST3 and ST5 may have a contact resistance of up to 1 mOhm each (datasheet maximum); 0.2 mOhm is an assumption for a better contact. The model is pessimistic for the terminals, because it puts all their heat into the board and none into the cables.

| Cooling | Terminal contact | First limit reached at | By | Terminals ST3, ST5 reach 125 degC at | FET lands reach 175 degC at |
|---|---|---|---|---|---|
| None, still air 25 degC | 0.2 mOhm | 40 A to 45 A | Socket ST2, 80 degC | 47 A to 53 A | 51 A to 57 A |
| None, still air 25 degC | 1 mOhm | 35 A to 38 A | Socket ST2, 80 degC | 40 A to 42 A | 46 A to 50 A |
| 1.75 K/W to air at 40 degC | 0.2 mOhm | 69 A to 76 A | Socket ST1, 80 degC | 78 A to 86 A | 90 A to 101 A |
| 1.75 K/W to air at 40 degC | 1 mOhm | 51 A to 54 A | Socket ST1, 80 degC | 56 A to 58 A | 74 A to 79 A |
| 1.0 K/W to air at 40 degC | 0.2 mOhm | 82 A to 90 A | Socket ST1, 80 degC | 92 A to 100 A | 107 A to 119 A |
| 1.0 K/W to air at 40 degC | 1 mOhm | 59 A to 61 A | Socket ST1, 80 degC | About 62 A | 86 A to 91 A |

The lower current holds for FETs at the upper limit of on-resistance, the higher one for typical FETs. The heat transfer to still air is itself uncertain: with 8 or 14 instead of 11 W/(m2 K) these currents move by about 12 % without a heat sink and by about 7 % with one.

- The limits are 125 degC for the terminals (datasheet of 7464000, p. 1), 80 degC for the sockets ST1 and ST2 (operating temperature in the maker's drawing FCR7350, revision of 2018-06-13; the maker's product sheet gives none) and 175 degC junction temperature for the FETs (datasheet p. 2). The laminate is ordered with Tg 150 degC.
- The sockets reach their limit first in every case. They carry only the pre-load current; their heat comes from the copper beside them.
- 1.75 K/W and 1.0 K/W are the total from the copper on the bottom side to the air: insulating pad, interface and heat sink together. The heat sink itself must be better than that. It lies under the FETs and does not cool the terminals.
- Area for the insulating **pad** of a heat sink on the bottom side, measured from the top left corner of the board as seen from the top: x 5 mm to 89 mm, y 24 mm to 62 mm. U51 and CX1 stand beside it at x 1.3 mm to 4.6 mm, y 39 mm to 46.3 mm. The tabs of TR1 and TR7 begin at x 4.1 mm. With the pad inside this area, the **metal** may cover only x 9.5 mm to 84.5 mm, y 28.5 mm to 57.5 mm. The model assumed metal from x 8 mm to the right edge, y 24 mm to 62 mm, so its figures with a heat sink are slightly optimistic in this respect.
- **Treat the heat sink as live and connect it to protective earth.** Without protective earth it would need reinforced insulation, for which the board is not designed. The pad must withstand 450 V DC continuously, also between two areas under it, and a 4 kV impulse. It must extend 4.5 mm beyond the metal on every side; in air, keep 3.0 mm from the metal to every live part. These values follow the insulation co-ordination in the design notes.
- The holes H1 (x 40.6, y 22.1), H2 (x 6.1, y 66.5) and H3 (x 82.0, y 66.5) lie outside this area, but a screw head of 6 mm at H1 reaches 1.1 mm into it. Cut the pad out there and set the metal back so that the pad still extends 4.5 mm beyond it: at H1 the metal may begin at y 29.6 mm at the earliest, later if the cut-out is larger. Use insulating brackets; do not make the heat sink larger.
- In an enclosure or in warmer air the current is lower. Pollution degree 2 means indoors, dry, without condensation or conductive dust, up to 2000 m. The ambient temperature range has not been worked out: the calculations use 25 degC and 40 degC only.
- The cable connectors on the terminals limit the current as well.

## Circuit, sheet by sheet

| Sheet | File | Content |
|---|---|---|
| Root | `efuse400v.kicad_sch` | The seven sheets, five mounting holes, six fiducials |
| 1 | `power_stage.kicad_sch` | Terminals, FETs TR1 to TR12, shunt R5 with amplifier U6, snubber, transient suppressors, pre-load path, isolated gate drivers, temperature sensor |
| 2 | `iso_supply.kicad_sch` | 208 kHz oscillator and two supplies for the high-voltage side. The energy crosses the barrier through 1 kV ceramic capacitors, which are not safety parts: this is not safe isolation |
| 3 | `voltage_sense.kicad_sch` | Input and output voltage: 200:1 dividers, linear optocouplers, "voltage present" LEDs, blinking above 25 V as long as the 12 V supply is on, comparators for the pre-load checks |
| 4 | `current_sense.kicad_sch` | Current signal across the barrier, hard-limit comparators, set-point switches, adjustable over-current comparators |
| 5 | `logic.kicad_sch` | ON and OFF buttons, power-on reset, pre-load timers, sequencer, four fault latches |
| 6 | `interface.kicad_sch` | Controller header, I/O expander, EEPROM, 16-bit ADC with 8:1 multiplexer, set-point DAC, -5 V supply, LEDs, test points |
| 7 | `supply.kicad_sch` | 12 V input, 5 V buck converter |

The board has three electrical domains:

| Domain | Reference | Contents |
|---|---|---|
| Low voltage | `GND`, `AGND` | 12 V input, 5 V supply, logic, controller interface, buttons and switches |
| HV1 | `GND_HV1`, the negative line of the 400 V circuit | Voltage dividers and their amplifiers |
| HV2 | `GND_HV2`, the common source node of the FETs | Gate drive, shunt amplifier, hard-limit comparators. This node moves between 0 V and the full input voltage |

**HV1 and HV2 are at line potential.** The test pads XTP1 to XTP8 on the bottom side belong to them; XTP9 to XTP13 and TP1 to TP13 are on the low-voltage side. The LEDs LED1 and LED2, the test pads on these domains and all copper on the high-voltage side are live. No high-voltage net lies below the line "HAZARDOUS VOLTAGE ABOVE THIS LINE" on any layer. On the bottom, however, the four mid-point nets of the coupling capacitors (C19 to C22, C26 to C29) reach about 3 mm below it, into the control side (y 100.4 mm from the top edge). They take the potential of the high-voltage side if a capacitor fails: the strip beside the line is not safe to touch either.

## Main parts

| Function | Reference | Part |
|---|---|---|
| Main switch | TR1 to TR12 | onsemi UJ4SC075005L8S, 750 V, 5.4 mOhm SiC cascode FET, TOLL |
| Shunt | R5 | Vishay WSLP3921L1000FEA, 0.1 mOhm |
| Shunt amplifier | U6 | TI INA240A2QDRQ1, gain 50 |
| Gate driver, main switch | U14 | ROHM BM61S41RFV-CE2, isolated |
| Pre-load switch, resistor, driver | TR13, R4, OC4 | Vishay SIHD2N80E, D2TO35 3.3 kOhm, VOMA617A |
| Linear optocouplers | OC1 to OC3 | Vishay VOA300-EF-X019T |
| Digital isolator | U15 | Skyworks Si8620BD-B-IS, wide body |
| Capacitive supplies | U20, U22, U23 | SE555Q oscillator, two IXDF604SIA bridge drivers |
| Buck converter | U36 | Vishay SiC464ED-T1-GE3 |
| Voltage dividers | R6, R7 | Vishay CDMV2512, 50 MOhm, 200:1 |
| ADC, multiplexer | U38, U37 | TI ADS8866, Vishay DGQ4051E |
| I/O expander, DAC, EEPROM | U30, U34, U39 | PI4IOE5V6416, MCP4725, BR24H128 |
| Transient suppressors | D1, D3 | Vishay 1.5SMC510A |
| Power terminals | ST3 to ST5 | Wuerth REDCUBE PLUG 7464000 and 7464100, press-fit, 120 A at 20 degC by datasheet; on this board far less, see [Current and temperature](#current-and-temperature) |

The bill of materials in `fab/assembly/` gives a manufacturer and a part number for each of the 348 fitted parts. Three positions stay empty: C41, R74, R77.

**Ordering notes, state of 2026-12-22.** They change; check them before you order.

- U14, BM61S41RFV-CE2, is marked "not recommended for new designs" by its maker. It is kept because the specification names it.
- No stock was found at the distributor checked (Digi-Key) for U6, U20, U22, U23 and U30; long lead times for D1, D3, U35, U43 and TR13, no stock of the 4.7 uF / 50 V capacitors, and few pieces of SW1 and SW2. For U30, PI4IOE5V6416LEX, the version the specification names, was in stock on 2026-12-22 (same package and supply range, -40 to 85 degC; its own datasheet was not read). No distributor was found that lists R6 and R7: ask the maker.
- The mating parts are suggestions and were not verified: ST6 Phoenix Contact 1803581; ST3 to ST5 Wuerth 74640016 (16 mm2, 120 A), 74640010 (10 mm2, 80 A), 7464006 (6 mm2, 60 A) or 7464004 (4 mm2, 50 A). The cable connector also limits the current.
- The assembly drawing in `fab/assembly/` shows all reference designators; 160 of the 348 fitted parts have none on the board.

## Files

| File | Contents |
|---|---|
| `efuse400v.kicad_pro` | Project settings: board minimums, net classes, ERC and DRC severities |
| `efuse400v.kicad_sch`, seven more `*.kicad_sch` | Schematic, see the table above |
| `efuse400v.kicad_pcb` | The board, routed, zones filled |
| `efuse400v.kicad_sym`, `efuse400v.pretty/`, `sym-lib-table`, `fp-lib-table` | Project library: the symbols and the footprints of this board, except the fiducials |
| `efuse400v.kicad_dru` | Creepage and clearance rules between the voltage domains |
| `docs/design-notes.md` | Requirements, calculations, insulation co-ordination, all deviations |
| `fab/` | Fabrication and assembly data, complete, with a [description](fab/README.md) |
| `KiCAD 400V DC eFuse protection.pdf` | The specification this project answers |
| `EFUSE_400V_V1.0_SDT_2022-03-27.PDF` | Vishay reference design, schematic, 8 pages. Its voltage marking 425 V to 450 V does not apply to this board: 430 V maximum |
| `EFUSE_400V_V1.0_PCB_2022-03-27.PDF` | Vishay reference design, layout, 8 pages |
| `IXD-604SI-SIA.pdf`, `PI4IOE5V6416Q.pdf`, `bm61s41rfv-c-e.pdf`, `d2to35.pdf`, `melfprof.pdf`, `sic46x.pdf`, `voa300.pdf`, `wslp3921-wslp5931.pdf` | Manufacturers' documents for some of the parts |
| `Screenshot 2026-03-15 094313.png` | Simplified circuit diagram of the power stage |

## Opening the project

Open `efuse400v.kicad_pro` with KiCad 10.0 or newer. All symbols and footprints are embedded in the schematic and board files. The project library lies beside them and is found automatically; only the footprint of the fiducials comes from the library that KiCad installs.

The project library contains symbols and changed copies of footprints from the official KiCad libraries, the work of the KiCad library contributors. In the copies the legend lines were moved and the designator on the fabrication layer was placed inside the body. The KiCad libraries are licensed under CC-BY-SA 4.0 with an exception for designs that use them (https://www.kicad.org/libraries/license/); the items in the project library that were copied from them remain under that licence.

## Fabrication status

**The fabrication data is complete; the board has never been built or tested.** Upload [`fab/efuse400v-fabrication.zip`](fab/efuse400v-fabrication.zip) to the fabricator and, for assembly, [`fab/efuse400v-assembly.zip`](fab/efuse400v-assembly.zip). [fab/README.md](fab/README.md) lists the options for the order form.

The board needs 4 layers with 70 um (2 oz) copper on all layers, including the inner ones, ENIG, all vias filled and capped (IPC-4761 type VII), and plated holes with a controlled diameter for the press-fit terminals.

The checks were run with KiCad 10.0.6 on 2026-12-23, with the zones refilled.

| Check | Result |
|---|---|
| ERC | 0 errors, 0 warnings |
| DRC, including the insulation rules | 0 errors, 0 unconnected items, 0 warnings |
| Board against schematic | 0 differences |
| Netlist of the schematic against the board, pin by pin | 390 parts, 1164 pins, no difference |
| Design size | 390 components, 348 of them fitted; 239 net names, 23 of them single pins left unconnected on purpose |

There are no warnings.

The schematic was compared with the reference drawings sheet by sheet; what differs is listed under [Deviations](#deviations-from-the-reference-design). Sheets 4, 6 and 7 of the reference were read a second time for the final netlist; sheets 1, 2, 3 and 5 rest on the first comparison. The reference designators are kept, so every sheet can be compared with the same sheet of the PDF.

Three more checks were made on the fabrication data itself. [fab/README.md](fab/README.md) has the figures.

- The nets rebuilt from the Gerber and drill files alone match the IPC-D-356 netlist: 2876 test points: 2870 on 239 nets and the six fiducials without a net, no net split, no unintended joint.
- The checks a fabricator runs on incoming data (gaps, copper width, annular rings, hole and edge clearances, solder mask, legend, paste): no gap between different nets and no copper width below the design minimums. Some values are tighter than the published limits of the fabricator checked: solder mask webs between the lands of small parts, and narrow notches between copper of one net. [fab/README.md](fab/README.md) lists them.
- Different plots of the same board agree: with and without aperture macros and X2 attributes, 11 of 11 layers.

No check replaces a prototype. **The board has not been built, and nothing has been measured.**

## Design decisions and assumptions

The specification leaves these points open. They were decided as follows.

| Point | Decision |
|---|---|
| Voltage rating | 400 V nominal and never above 430 V, because the suppressors D1 and D3 have a stand-off voltage of 434 V. The reference schematic is marked 425 V to 450 V at the input: this board must not be used there. The distances are drawn for 450 V |
| Insulation | IEC 60664-1, pollution degree 2, material group IIIa, up to 2000 m altitude, overvoltage category II. Low to high voltage: 4.5 mm creepage, 3.0 mm clearance. Between the high-voltage nodes: 2.25 mm, functional insulation |
| Current | The reference is made for 100 A. The thermal model of this board does not support any current as a rating, because the contact loss of the terminals and the limits of the sockets decide it and are not measured |
| Layers and copper | 4 layers of 70 um, as in the reference: the high-current paths use all four layers in parallel |
| "Ground layer on top and bottom" | On the low-voltage side both outer layers carry a ground area. In the power stage they carry the high-current copper; below it they carry areas of the references `GND_HV1` and `GND_HV2` |
| "Fourteen through-holes" | Read as the fourteen plated through-holes of the controller header ST7. The board has further through-holes: terminals, sockets, buttons, test points, vias and mounting holes |
| Reference designators | Those of the reference design are kept, so that schematic and layout can be compared with the PDF files. Added parts have new numbers |
| Symbols and footprints for special parts | Drawn from the datasheets. The others are taken from the KiCad libraries. All are embedded in the project and supplied as a project library |

## Deviations from the reference design

[docs/design-notes.md](docs/design-notes.md#deviations-from-the-reference-design) gives the detail for each line.

| No. | Change | Why | Evidence |
|---|---|---|---|
| D1 | R34, oscillator: 100 Ohm to 1 kOhm | The timing printed in the reference (2.52 us, 2.29 us) needs 1 kOhm. With 100 Ohm the discharge pin would carry about 118 mA | SE555Q datasheet p. 8, calculation |
| D2 | C64, 10 nF, added at the control pin of U20 | Unused control pin needs a bypass | SE555Q datasheet, application figure |
| D3 | C65, 4.7 uF, added at the output of U1 | The regulator needs at least 2.2 uF with low series resistance close to it | LT3080 datasheet |
| D4 | U38 analog supply: 5 V to 3.3 V; reference capacitor 1 uF to 10 uF | Absolute maximum of the supply pin is 4 V. The datasheet demands 10 uF | ADS8866 datasheet p. 1, p. 4 and p. 5 |
| D5 | I2C bus and its pull-ups: 5 V to 3.3 V | MCP4725 and BR24H128 run from 3.3 V; the inputs of the DAC may exceed its supply by 0.3 V only | MCP4725 datasheet p. 3 |
| D6 | U43 supply: 5 V to 12 V through 100 Ohm (R110) | Single-supply range is 7 V to 36 V | DG449 datasheet p. 1 and p. 4 |
| D7 | R109, 4.7 Ohm, added in series with the boot capacitor of U36 | Recommended for the SiC463 and SiC464 | SiC46x datasheet p. 2 |
| D8 | D1, D3: 1.5SMC480A to 1.5SMC510A-M3/57T | Stand-off voltage of the reference part is 408 V, too close to 400 V. The 540 V type would clamp at 740 V, too close to the 750 V of the FETs | 1.5SMC datasheet p. 2 |
| D9 | R58: 47 kOhm to 62 kOhm | Current limit 3.9 A instead of 5.1 A. The regulator is rated 2 A, the inductor 3 A | SiC46x datasheet p. 12 |
| D10 | R111 to R119, 100 kOhm, added | Inputs that would have no defined level without a controller, and unused pins | Schematic: nothing else sets the level of these pins |
| D11 | Pin numbers of U2, U5, U10, U44, OC4, R6, R7 as in the datasheets | The reference uses its own numbering. The connections are the same | Datasheets of the parts |
| D12 | Shunt R5 with separate sense pads | The Kelvin connection is then part of the netlist and is checked | WSLP datasheet |
| D13 | Annotations: 9.1 %, 89.2 %, 25 V | The values printed in the reference do not follow from its resistors | Calculation |
| D14 | U35: TSZ122 to OPA2188 | It runs from +5 V and -5 V. The TSZ122 allows 6 V in total | TSZ122 datasheet p. 3 |
| D15 | L1: 22 uH to 10 uH | The inductor series ends at 10 uH | IHLP-2525CZ-01 datasheet p. 1 |
| D16 | U37 pin 12 connected to `MEAS_TEMP` | The reference drawing has a gap in this wire | Reference schematic, sheet 6 |
| D17 | Other parts for ST1, ST2, T1, T2; other package for U39; SN74LVC3G14DCUR instead of TC7WZ14FK (U3, U19, U31, U33); 74VHC02MTCX instead of 74VHC02FT (U17, U18, U24, U25) | Replaced by parts with a public datasheet. The logic parts have the same function and pin numbers. U39 without exposed pad | Datasheets of the new parts |
| D18 | U15: Si8620BB, SOIC-8, to Si8620BD-B-IS, wide body | The lands of the small package are too close for the 4.5 mm creepage of the barrier. The wide package leaves 7.25 mm | Si861x/2x datasheet p. 18 |
| D19 | U43 ground pins, R86, CX48: `GND` to `AGND` | They sit in the analog area. The two grounds are joined at NT1 | Layout |
| D20 | OC1 to OC3 ordered in the transfer-gain bins E and F; R100: 22 kOhm to 20 kOhm; R101, R102: 43 kOhm to 41.2 kOhm | With the resistors of the reference the trimmers P1 to P3 cannot calibrate every coupler | VOA300 datasheet p. 2 and p. 3, calculation |
| D21 | C66, 100 nF, added at pin 1 (VCIN) of U36 | The pin needs its own capacitor close to it | SiC46x datasheet p. 22 |
| D22 | R38, R39: MELF size 0204 (MMA02040C1008FB300) instead of 0102 | Same value, higher pulse rating | Pulse graph in the datasheet of the resistors, `melfprof.pdf` p. 5 and p. 6 |
| D23 | R18, gate resistor: MELF size 0204 (MMA02040C1008FB300) instead of 0102, on the top side | 120 W to 150 W (calculated) at each switching edge; about 15 W allowed for size 0102, about 900 W for 0204 at 1 us | Pulse graph in `melfprof.pdf` p. 5 and p. 6, calculation |

## Open points

These can only be closed on hardware.

**These measurements are made on live parts.** The HV2 domain and the source node move between 0 V and the full input voltage. Never connect the ground clip of an oscilloscope, or any earthed or hand-held instrument lead, to the high-voltage side. Use differential probes rated for at least 1000 V, both between the inputs and to earth, and meters and leads marked CAT III 1000 V (rules). Never lift the protective earth of an oscilloscope and never feed it through an isolation transformer to make it "floating": its case can then be live. Attach and move probes only with the source disconnected and the board discharged. Close the cover before the voltage is raised, and read the instruments from outside. Measure temperatures with an infrared camera or an isolated sensor. Follow the order of [First power-up](#first-power-up).

- **Cooling.** Without the losses of the terminals, the thermal model gives a hottest point of about 106 degC with typical FETs and 146 degC with FETs at the upper limit of on-resistance at 50 A in still air at 25 degC. The datasheet allows up to 2.5 W more per terminal at 50 A, 5.6 W at 75 A and 10 W at 100 A; [Current and temperature](#current-and-temperature) shows what that means. The model has not been compared with a measurement. Measure the temperature of ST1 to ST5 and of the FETs, and raise the current in steps. A heat sink on the bottom side needs an insulating pad, because the copper there is live.
- **Turning off a current.** D1 and D3 do not make a high current safe to switch off, see [Safety](#safety). A capacitor at the input is needed; its size is in the [design notes](docs/design-notes.md#transient-suppression). Measure the voltage across the switch in the first tests, beginning at low voltage and low current.
- **Supply of the HV2 domain.** The calculation gives no reserve for the +18 V supply, see [the design notes](docs/design-notes.md#isolated-supplies). At +100 A the rectified voltage is about 17.3 V with a typical optocoupler and about 15.7 V with one of minimum gain, before the drop of the regulator. The gate supply can then fall into the lock-out range of the driver (14.1 V to 14.9 V). The switch opens without a latched fault and may close again. **This is not solved in this revision.** Do not use high current before this supply has been measured under load.
- **One gate resistor for twelve FETs.** As in the reference. Check for ringing and for current sharing during switching.
- **Suppressors D5, D6, D7.** Their breakdown begins at 10.5 V and the rails they protect are near 11 V, as in the reference. They can conduct in normal use. Check their temperature. Keep the 12 V input between 12.0 V and 12.6 V.
- **Pulse load of R1, R2, R36 and R37.** These four resistors can exceed the pulse rating in their datasheets when the voltage changes fast. Circuit and values are those of the reference design. The load is calculated, not measured. Measure the edge speed and the resistor values on the first board before any test at fault current:

  | Part | Calculated load | Limit from the maker's pulse graph | Kept up to |
  |---|---|---|---|
  | R1, R2, snubber, CMA02040X1009GB300 | 21.5 A, 4.6 kW, 2.3 mJ each for a sudden step of 430 V; about 1.8 kW each at 430 V/us | About 450 W, 6.7 A | About 130 V/us between the terminals |
  | R36, R37, supply of HV1, MMU01020C1009FB300 | About 1.1 kW each when the source node moves at 430 V/us, for example at an output short | About 50 W, 2.2 A | About 90 V/us at the source node |

  R18, R38 and R39 have the larger size 0204 (D22, D23) and are inside their pulse rating at the calculated load. R18 is the only gate resistor for all twelve FETs. If it fails open, the driver can no longer control the gates and the switch may stay closed. Check its value after the first switching tests.
- **Loop stability of the 5 V converter** with the 10 uH inductor and the compensation of the reference has not been simulated.
- **Set-point switches.** They are hexadecimal: the positions A to F are possible and give settings up to 165 A. Use the positions 0 to 9 only. At 00 the set point equals the zero-current signal and the fuse may trip at once; the usable range starts at 01.
- **Photodiode amplifiers U41 and U42.** The tracks from OC1 to OC3 are up to about 71 mm long. The phase margin, estimated for tracks of up to 105 mm, is only 10 to 15 degrees. Look for ringing at the outputs in the first tests; 22 pF to 33 pF across R100, R101 and R102 (the board has no place for them) would damp it.
- **12 V distribution.** The 12 V track from D25 to the converter also feeds the two bridge drivers and carries their 200 kHz noise. Check the ripple at C40 and at U22.
- **Locating pins of ST1 and ST2.** Ask the maker, or measure a part, whether the pins are connected to the contact.
- **The +3.3 V supply comes from the controller header.** Without a controller the ADC, the EEPROM and the I2C bus are not powered. The fuse itself works without them.

## First power-up

Nothing here has been tried. The steps, times and limits are cautious rules, not datasheet figures, unless a datasheet is named. Read [Safety](#safety) first. If a step fails, stop.

**Before you start.** Check D1 and D3 (cathodes to `+HV_OUT` and `+HV_IN`). Check that ST3, ST4 and ST5 are not shorted to each other or to the 12 V ground. Check each of C19 to C22 and C26 to C29 for a short with an ohmmeter. Make the barrier test described in the [design notes](docs/design-notes.md#test-of-the-barrier). **The barrier stays charged to the test voltage:** lower it to zero, join the two groups for 10 s through 10 kOhm or more, rated 1000 V DC, and measure between them before you touch the board or remove the links. Fit the pad and the heat sink, test the pad as described in the [design notes](docs/design-notes.md#test-of-the-barrier), then fit a cover. Connect the low-voltage ground and the heat sink to protective earth, each with its own wire. The wire of the heat sink must be as thick as the power cables and must not go through ST6 or the board. Put the DC fuse in the line: 10 A or less up to step 6; from step 7 on not above 32 A without a heat sink and 50 A with one. Between the source and the fuse put a two-pole disconnector for DC, rated 500 V or more and able to break the full current of the source. It must be lockable in the off position and have a remote emergency-off button that you can reach without coming near the board. If the load can feed back, it needs its own fuse and disconnector too. Test the emergency-off without voltage. A second person must be present who knows this button and first aid for electric shock.

**Every step with voltage on the terminals, in this order.** Attach the probes and close the cover with everything off; only for the trimmers in step 2, at 60 V DC at most, may the cover be open. Switch on the 12 V first: 5 V OK must be lit, and no fault LED may stay lit after pressing OFF. Close the disconnector only with the source at 0 V, then raise it slowly. Afterwards: OFF, source to 0 V, open and lock the disconnector, discharge and measure as described under [Safety](#safety), 12 V off. **In an emergency** (smoke, arc, noise, a reading that you do not understand): press the emergency-off, do not reach for the board, and discharge before anyone touches it. If a person is in contact with the voltage, switch off first and do not touch the person before.

1. **12 V only, 400 V side disconnected, current limit 0.5 A.** The current should be below 0.2 A (calculated). TP1 shows 4.9 V against TP8, XTP1 against XTP3 16 V to 18.5 V, XTP5 against XTP7 5 V. Set P1: 1.65 V between TP11 and TP13 (AGND).
2. **12 V on, fuse off, then 60 V DC at most from an isolated supply, limit 0.2 A,** positive to ST3 and ST5 together, negative to ST4. TP9 is the test pad marked V_IN; TP10 is the test pad marked V_OUT, between TP9 and TP11. The same words beside P3 and P2 name the trimmers, which are on the bottom side. Set P3 at TP9 and P2 at TP10 to 6.6 mV per volt: 0.396 V at 60.0 V. Check at 30 V: 0.198 V.
3. **60 V on ST3 only, no load.** Press ON: after about 0.25 s FUSE ON lights and ST5 to ST4 shows nearly the input voltage. After OFF the output can stay charged or float up through leakage; that is no fault. Switch off, disconnect and discharge, short ST5 to ST4, then start: the start must fail with FAIL PRE SHORT. Press OFF to clear the fault. Disconnect, discharge and remove the short. Then 47 uF (rated 100 V or more, correct polarity) at the output: the start must fail with FAIL PRE CAP. (Above about 70 uF to 79 uF the first check fails instead and shows FAIL PRE SHORT; calculated.) Disconnect, discharge and remove the capacitor.
4. **60 V or less, source limit 20 A.** Fit no input capacitor yet: up to 10 A at 60 V none is needed for up to about 25 uH of source and cable (calculated). Connect the load through its own DC switch, after FUSE ON is lit. Check the trip at the settings 05 and 10 in both directions, and the voltage across the switch at each opening. Stop if the peak is above 600 V. For the reverse direction feed ST5 and load ST3 after the switch has closed.
5. **No load, source limit 0.2 A.** Start at 0 V and raise the voltage slowly, 10 V/s or less, to 120 V, 200 V, 300 V and 400 V. Stay 10 minutes at each step. Check the input current, TP9 and TP10, ON and OFF, the edge speed and the peak voltage at the switch. Stop if the peak is above 600 V or an edge is faster than 90 V/us.
6. **Off, disconnected, discharged and measured.** Check the values of R18, R1, R2, R36 and R37, and look at D5 to D7. The assembly drawing shows where they are; R36, D5 and D7 have no designator on the board.
7. **High current at low voltage, source up to 60 V.** Fit an input capacitor directly at ST3 and ST4 first: D1 and D3 do not hold a high current at 60 V either. Size at 60 V: at least 0.014 uF for each microhenry of source and cable at 50 A, growing with the square of the current (calculated). Above 10 A, first replace the DC fuse of the first tests with a larger one, not above 32 A without a heat sink or 50 A with one. Take 5 A, 10 A, 20 A, 30 A, then steps of 5 A, 30 minutes each. Do not go above the lower figure of the first limit in the table under [Current and temperature](#current-and-temperature) for your cooling, and not above the rated current of the fuse. Stop at 80 degC on ST1 and ST2 and at 125 degC on ST3 to ST5. The +18 V supply (XTP1 against XTP3) must stay at 16 V or more, the datasheet minimum of U14.
8. **400 V with the input capacitor** that the [design notes](docs/design-notes.md#transient-suppression) require: more than 2 A must not be switched off at 400 V without it. Switch off 2 A, 5 A, 10 A, 20 A, then steps of 5 A, and measure the peak voltage each time. Before each step calculate the capacitor again for the new current: the size grows with its square. Take the next step only if the peak is below 600 V. Never go above the current that step 7 has shown to be within the temperature limits, nor above the rated current of the fuse.
9. **The hard trip only after all of this,** at 60 V at most, behind a closed cover, remote controlled, nobody near. The input capacitor needs at least 0.6 uF for each microhenry of source and cable at 330 A and 60 V (calculated). The real peak is higher than 330 A, because the current goes on rising until the switch opens and the capacitor itself feeds the short; this delay has not been measured. These documents give no procedure for a hard trip or a short circuit at 400 V. Do not try it without your own calculation of the peak current and energy and a test place made for short-circuit tests.

Except for the 47 uF of step 3, use no load capacitance above 34 uF in steps 3 to 5. **After every test:** OFF, disconnect the source, discharge both sides, measure, and switch off the 12 V last, so that the LEDs keep working. If the 12 V fails under load, the gates lose their supply and the switch opens at the full current without a latched fault.

## Safety

**HAZARDOUS VOLTAGE AND ENERGY. RISK OF DEATH, BURNS AND FIRE.**

- **Who may work on it.** Only persons with electrical training for high-voltage DC systems, who can judge the danger and follow the safety rules that apply where they work. Never work on it alone.
- **It is an open board.** Every part of the high-voltage side is live and can be touched: terminals, FET tabs, LED1, LED2, test pads, and the sockets ST1 and ST2. It needs an enclosure or a cover, and an interlock, before anyone else can come near. ST2 is connected directly to `+HV_IN`, and ST1 through R4 (3.3 kOhm). Both are live whenever the source is on, also when the fuse is off. ST1 and ST2 are for an external pre-load resistor only, never for a meter. That resistor must not be below 3.3 kOhm and must be rated for 500 V DC, 12 J in 250 ms and 56 W into a short.
- **Isolation: no class is reached.** The distances on the board are drawn to the values for basic insulation at 450 V DC, pollution degree 2, overvoltage category II, up to 2000 m, and the isolators and optocouplers were chosen by datasheet for it. None of this has been tested. The barrier as a whole is not even proven as basic insulation, because the isolated supplies couple through 1 kV ceramic capacitors. These are not safety capacitors (class Y) and can fail as a short circuit. The board does not have the distances for reinforced insulation.
- **Treat the low-voltage side as hazardous.** This includes the 12 V input, the controller header, the buttons, the rotary switches and the test points. Connect its ground (ST6 pins 1 and 3) to protective earth and also put it behind additional insulation: the earth connection alone is not sufficient. The board has no terminal made for protective earth: ST6 is rated 8 A, and its tracks have not been calculated for a fault current. If the barrier fails, this path can open before the DC fuse clears. Connect the earth wire first and remove it last. The 12 V supply must have an output that is isolated from the mains and may be earthed. Earthing makes a barrier fault less dangerous; it does not make the control side safe to touch. Never connect a computer or an instrument to it without separate isolation. Operate the buttons and switches through an insulating cover.
- **Mains.** The insulation is not suitable for a source in overvoltage category III.
- **"Off" is not disconnection.** The switch is a semiconductor. It gives no galvanic separation. Leakage current flows when it is off: about 10 uA is enough to lift an unloaded output to 430 V, because almost only the 50 MOhm divider loads it (calculated). **So the output can carry the full input voltage with the fuse off.** The same holds for ST3 when ST5 is fed. The switch can also fail as a short circuit. Then the OFF button and both trips have no effect, and only the external fuse and the disconnector remain. The same can happen if R18 fails open. Disconnect and lock the source before you work on the load.
- **The switch can open and close again without warning.** If the gate supply sags, the switch opens without a latched fault and may close again. A connected controller can also switch it on. An open switch, a dark FUSE ON LED or a lit fault LED is no permission to touch the load.
- **Stored energy.** The board has no discharge resistor. After switching off, only the 50 MOhm dividers discharge the load: 34 uF at 430 V hold 3.1 J and need almost an hour to fall below 60 V (calculated).
- **Discharge.** Use 10 kOhm, rated 25 W continuous and at least 500 V DC, fully insulated, with leads and clips for 1000 V; never a direct short. Disconnect and lock everything that can supply voltage: the source and also the load, if it contains a battery, a drive or a capacitor bank. Do this with disconnectors outside the board, not by pulling plugs. A capacitor behind an open disconnector stays charged, and the readings on the board do not show it: discharge and measure it separately, at its own terminals, in the same way. Leave the 12 V on. Connect the resistor from ST3 to ST4, then from ST5 to ST4. From 430 V to 60 V it takes 20 ms per uF (calculated): 0.7 s for 34 uF, 20 s for 1000 uF. Leave it on at least three times as long. Then measure ST3 to ST4, ST5 to ST4, ST3 to ST5, XTP3 to ST4, and ST4 to the ground of the control side and to protective earth, and measure again after one minute. Test the meter on a known voltage before and after. Do not touch the board unless every reading is below 10 V DC both times (rule). A higher reading means that something still feeds the board: stop and find it. Use a two-pole meter with leads marked CAT III 1000 V, and wear insulating gloves rated for at least 1000 V and eye protection until the measurement is done (rules). The resistor carries up to 43 mA: touching it or its leads can kill.
- **A dark LED does not mean that there is no voltage.** LED1 and LED2 are supplied from the 12 V input. Without 12 V they are dark even at 430 V, and below about 25 V they are dark in any case. They blink; a dark moment is normal. Measure with a meter before touching anything.
- **Never switch a live source onto the board.** A contactor, a switch or a plug that applies 400 V at once is the sudden step that overloads R1 and R2 (see the table under [Open points](#open-points)). Connect the source at 0 V and raise it slowly. A battery or a DC bus cannot do this: it needs an external pre-charge circuit that raises the voltage at ST3 slowly before the main contact closes. The pre-load of the board does not do this for its own input. Without such a circuit do not connect such a source. The calculated limit is about 130 V/us between the terminals and 90 V/us at the source node; nothing has been measured.
- **Never plug or unplug ST3, ST4, ST5, ST1 or ST2 with voltage on the board or current flowing.** They are not made to break a DC current. An arc at 400 V DC does not go out by itself and burns.
- **Never switch off more than 2 A at 400 V without an input capacitor.** One suppressor (D1 or D3) absorbs at most about 2 J at 25 degC (calculated from its datasheet) and holds 698 V only up to about 2 A. Above that its voltage can exceed the 750 V of the FETs, so without a capacitor directly at ST3 and ST4 no inductance of source and cable is allowed. Measure the inductance of source and cable; if you cannot, count at least 1 uH for each metre of cable pair, plus that of the source (rule of thumb). Calculated size for each microhenry at 430 V: 0.83 uF at 50 A, 3.3 uF at 100 A, 36 uF at the hard trip of 330 A. **This capacitor covers only current that flows from ST3 to ST5.** If the load side can feed current back, the same limit of 2 A holds for that direction. A capacitor directly at ST5 and ST4 would then be needed too. It counts as load capacitance: together with the load 34 uF at most with R4 alone. That is not enough for a hard trip in this direction if source and cable have more than about 1 uH (calculated). **The pre-load works only from ST3 to ST5.** With the source at ST5 and ST3 discharged, the switch closes without pre-charge: do not start in this direction with a capacitor or a load at ST3. The conditions are in the [design notes](docs/design-notes.md#transient-suppression).
- **Such a capacitor is a hazard of its own.** A short circuit at the output rises faster with it: about 430 A more in each microsecond with 1 uH between capacitor and short (calculated). It stores energy: 1000 uF at 430 V hold 92 J and would need about 27 hours to fall below 60 V through the board. It needs its own fixed discharge resistor, its own pre-charge and a fuse.
- **Inductive loads.** D1 carries the current of an inductive load after switching off. Its datasheet allows 200 A for 8.3 ms. Above that, or for a load above about 200 uH at 100 A (rule), fit a freewheeling diode at the load.
- **Load during the start: none.** Keep every load switched off, by a switch of its own that is made for 400 V DC, until FUSE ON is lit and the output voltage has been measured; never plug it in under voltage. FUSE ON shows the command only. With R4 alone, a load below 27.4 kOhm makes every start fail (calculated). The largest load capacitance is 34 uF, or 68 uF with an external 3.3 kOhm. Wait at least 12 s after a failed start; after three failed starts let R4 cool to room temperature. If the pre-load does not end after 250 ms, switch off at once: R4 takes only 3.5 W continuously on the test board of its datasheet and can overheat and burn.
- **Reversed polarity.** The 400 V terminals have no protection against it. If the source is connected the wrong way round, D3 or D1 conducts and shorts it. Check the polarity before connecting; the external DC fuse must be in place. D1 and D3 survive only if the fuse clears with less than about 160 A2s (calculated from the datasheet surge current); otherwise expect them to be destroyed.
- **Hot surfaces.** The terminals ST3 and ST5 can reach 125 degC at 40 A to 53 A without a heat sink (calculated). FETs, shunt, R4, heat sink and cable connectors get hot too, and stay hot after switching off. Let the board cool, and measure the temperature before you touch it, after the measurement for absence of voltage.
- **No protection against overheating.** The temperature sensor is only reported to the controller; it does not open the switch. Set the trip no higher than the current that your own temperature measurements allow.
- **Set the trimmers first.** Until P1 is set, the adjustable trip is wrong: at a setting of 99 A it can act at more than 200 A. **Never set the trimmers with more than 60 V DC on the terminals.** P1: disconnect the 400 V side, supply 12 V only, and set 1.65 V between TP11 and TP13 (AGND). P2 and P3: connect one isolated, current-limited supply of at most 60 V DC to `+HV_IN` and `+HV_OUT` together, negative to HV-, and set 6.6 mV per volt: P3 at TP9 (V_IN), P2 at TP10 (V_OUT), for example 0.396 V at 60 V. The pre-load checks are also wrong until P2 and P3 are set. The trimmers are on the bottom side, the same side as live copper; use an insulated tool. At operating voltage do not touch them: compare TP9 and TP10 with an isolated meter at ST3 and ST5 (2.64 V at 400 V). 60 V lies below the range for which the optocoupler datasheet states its linearity, so the error at 400 V has no datasheet limit. If a signal is more than 3 % off, or the two differ by more than 2 % (rules), switch off, discharge and set again at 60 V with a correction. Never use these signals to decide that the board is free of voltage.
- **Do not use it as the only protection.** Put a fuse for DC in the positive line, directly at the source and before the board. If the load side has its own voltage, put a second fuse there. Use cables and connectors insulated for at least 500 V DC and made for the rated current of the fuse. For each fuse: rated voltage 500 V DC or more (rule; an AC rating does not count). Breaking capacity above the largest short-circuit current of the source, at its time constant L/R. Rated current not above the lowest limits calculated for the cooling: 32 A without a heat sink, 50 A with one; 10 A or less up to step 6 of [First power-up](#first-power-up). A larger fuse only after your own temperature measurements allow it. The fuse protects the cables and limits a fire; it does not protect the board against overheating.
- **Locating pins of ST1 and ST2.** They are metal in the maker's photographs. Treat all four of each socket as live. The maker does not say whether they are connected to the contact. Their holes are unplated and the pins are not soldered. They are 3.4 mm long in the maker's sheet of 2022 and 4.4 mm in an earlier one, so they stand out 1.8 mm to 2.8 mm on the bottom side. The copper keeps 2.25 mm from their holes; keep the heat sink and the enclosure away from them too.
- **Mounting.** Use screws, washers and spacers of insulating material only at the five mounting holes H1 to H5. At H5 the screw head must not be larger than 6 mm: the header ST7 begins 3.6 mm from the centre of the hole. High-voltage copper comes to 1.0 mm from the board edge on all four layers, low-voltage copper to 0.8 mm. Keep metal and hands away from the edges; do not hold the board in card guides. The enclosure needs its own insulation distance on every side, and also to the pins of ST1 and ST2 on the bottom.
- **No compliance or certification.** The board has not been assessed, tested or certified against any safety, EMC or product standard. The creepage and clearance values follow IEC 60664-1 as a design rule; that is not a statement of conformity.
- **Not built, not tested.** There is no measurement behind any figure in this repository.

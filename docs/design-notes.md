# Design notes

> **DANGER: 400 V DC CAN KILL. THIS BOARD HAS NEVER BEEN BUILT OR TESTED.**
>
> - The control side (12 V, buttons, switches, header) is **NOT safely isolated** from the 400 V side: ceramic capacitors that are not safety parts bridge the barrier. Treat it as live; connect it to protective earth and also cover it with additional insulation.
> - **No current is a proven rating.** 100 A is the aim of the reference design, not a rating of this board.
> - After switching off, the board stays charged. Nothing on it discharges the capacitors quickly, and a dark LED proves nothing.
> - Only persons trained for high-voltage DC work may build, connect or measure it, and never alone.
> - Read [Safety](../README.md#safety) and [First power-up](../README.md#first-power-up) in the README first.

These notes hold the requirements, the calculations and the insulation co-ordination behind the board, and the full list of deviations from the reference design. The board is a KiCad capture of the Vishay reference design "eFUSE_400V" V1.0; "the reference" below means the two `EFUSE_400V_V1.0_*.PDF` files in the repository root.

All figures are calculated from component values and datasheets. Nothing has been measured. "Typical" and "maximum" are datasheet terms. Datasheet pages are PDF pages.

## Requirements

From the specification, `KiCAD 400V DC eFuse protection.pdf`:

| No. | Requirement | How it is met | Evidence |
|---|---|---|---|
| S1 | KiCad schematic and board of a 400 V DC electronic fuse | KiCad 10 project `efuse400v` | Project files |
| S2 | Uses PI4IOE5V6416LEX, IXDF604SIA, BM61S41RFV-CE2, SIC464ED-T1-GE3, with their own symbols | U30, U22 and U23, U14, U36. U30 is ordered as PI4IOE5V6416Q2LEX, the automotive version whose datasheet is in the repository | Schematic, BOM |
| S3 | Root sheet with 7 hierarchical sheets, consistent with the reference files | Seven sheets with the division of the reference; reference designators kept | Schematic: each sheet can be compared with the same sheet of the PDF |
| S4 | No connectivity errors | ERC: 0 errors | ERC report |
| S5 | Power tracks wider than signal tracks | Signal tracks 0.2 mm, a few 0.3 mm. Supply tracks 0.3 mm to 0.5 mm, 0.2 mm or 0.25 mm at fine-pitch pins. Gate drive mostly 0.4 mm and 0.5 mm. Tracks of +HV_IN and +HV_OUT 0.6 mm and 1.0 mm, for small currents only; the high-current paths are copper areas | Board setup, tracks on the board |
| S6 | "Fourteen through-holes are present on the PCB" | Read as the fourteen plated through-holes of the controller header ST7. The board has further through-holes: terminals, sockets, buttons, test points, vias and mounting holes | ST7, 14 plated holes of 1.10 mm, drill report |
| S7 | Ground copper on top and bottom | Ground areas on both outer layers of the low-voltage side | Areas `GND` and `AGND` on `F.Cu` and `B.Cu` between the parts and tracks of the low-voltage part, joined to the ground plane on layer 2 |
| S8 | 90 mm x 150 mm | Outline 90 mm x 150 mm | 90.000 mm x 150.000 mm on `Edge.Cuts` |
| S9 | No design-rule violations | DRC: 0 errors, 0 unconnected items | DRC report |
| S10 | Parts may be replaced by equivalents; library data for special parts | Replacements D8, D14, D15, D17, D18, D20, D22 and D23 below. Symbols and footprints are embedded in the project and supplied as a project library | Schematic, board |

From the reference design:

| No. | Property | This board |
|---|---|---|
| R1 | Bidirectional switch, 6 + 6 FETs with common source, shunt 0.1 mOhm between the two source groups, 100 A | Same circuit and FET type. 100 A is the aim, not a rating of this board |
| R2 | Pre-load through 3.3 kOhm and an 800 V FET; sockets ST1 and ST2 for an external resistor in parallel | Same. The external resistor must not be below 3.3 kOhm |
| R3 | Snubber C-R-R-C across the switch, suppressors from each terminal to HV ground | Same circuit, suppressor type changed (D8) |
| R4 | Three separate domains (not safely isolated) with capacitively coupled supplies at about 200 kHz | Same, two 100 nF / 1 kV capacitors in series per leg |
| R5 | Isolated gate driver at 18 V, optocoupler for the pre-load gate, digital isolator, linear optocouplers for analog values | Same |
| R6 | Current signal 1.65 V +/- 0.5 V per 100 A; hard limit on the high-voltage side, adjustable limit on the low-voltage side | Same |
| R7 | Sequencer in discrete logic with latched faults | Same |
| R8 | Controller interface with 14-pin header | Same, bus supply changed (D5) |
| R9 | Terminals at the top edge, FETs in two rows with the shunt between them, barrier across the board, low-voltage parts in the lower third, 4 layers of 70 um | Same arrangement |

## Voltage limits and part ratings

This is no rating of the board.

| Quantity | Value | Set by |
|---|---|---|
| Nominal voltage | 400 V DC | Specification |
| Highest voltage, never to be exceeded | 430 V DC | Stand-off voltage of D1 and D3, 434 V (1.5SMC datasheet p. 2) |
| Voltage used for creepage and clearance | 450 V DC | Next design step above the limit |
| Continuous current | None proven. Design aim 100 A | See [Temperature with the losses of the terminals](#temperature-with-the-losses-of-the-terminals) |
| Terminals ST3 to ST5 | 120 A at 20 degC for the part alone; on this board far less | 7464000 datasheet p. 1 |
| FETs | 750 V; 120 A each up to 144 degC case temperature | UJ4SC075005L8S datasheet p. 2 |

## Losses at 100 A

Six FETs in parallel per direction, two groups in series, plus the shunt: R = 2 x RDS(on) / 6 + 0.1 mOhm. RDS(on) from the UJ4SC075005L8S datasheet p. 2, at a gate voltage of 12 V.

| Case | RDS(on) | Resistance | Loss at 100 A | Per FET |
|---|---|---|---|---|
| Typical, 25 degC | 5.4 mOhm | 1.90 mOhm | 19 W | 1.5 W |
| Maximum, 25 degC | 7.2 mOhm | 2.50 mOhm | 25 W | 2.0 W |
| Typical, 125 degC | 9.3 mOhm | 3.20 mOhm | 32 W | 2.6 W |

The shunt takes 1.0 W of this (rated 9 W, WSLP datasheet p. 1). Copper and terminal losses come on top. The terminals add up to 1 mOhm each (7464000 datasheet p. 1, maximum), that is up to 10 W each at 100 A.

The step from junction to case is small (0.13 degC/W maximum, datasheet p. 2, so 0.3 degC). The path from the board to the air decides the temperature. The first estimate was made for a preliminary layout with a two-dimensional resistive and thermal model of the board (1 mm grid, 25 degC ambient, typical FETs, contact losses of the terminals not included). "h" is the heat transfer per side: 11 W/(m2 K) stands for still air, 50 for a strong fan, 80 for a heat sink.

**This table is superseded by the one under [Temperature with the losses of the terminals](#temperature-with-the-losses-of-the-terminals). It leaves out the terminals and must not be used to choose a current.**

| +HV_OUT strip at the right edge | Current | h | Loss | Hottest point |
|---|---|---|---|---|
| Three layers | 50 A | 11 | 10.6 W | 113 degC |
| Four layers | 50 A | 11 | 10.0 W | 108 degC |
| Three layers | 100 A | 50 | 50.6 W | 184 degC |
| Three layers | 100 A | 80 | 39.3 W | 108 degC |
| Four layers | 100 A | 80 | 37.2 W | 104 degC |

- Without a heat sink the on-resistance rises faster than the board can cool above about 50 A, even without the losses of the terminals. With these losses the first limit is reached at 35 A to 45 A, see below. With FETs at the upper limit of on-resistance this first model gives 148 degC at 50 A; the model on the copper of this layout gives 146 degC, without the losses of the terminals.
- A fan alone is not enough for 100 A.
- The heat sink belongs on the bottom side under the FETs, held with insulating brackets and screws; the holes H1, H2 and H3 lie outside its area, but a 6 mm screw head at H1 reaches 1.1 mm into the pad area: cut the pad out there. The copper there is at line potential. The README gives the area and the requirements of the insulating pad. Connect the heat sink to protective earth and treat it as live. Without protective earth the insulation is not sufficient. At H1 to H5 use screws, washers and spacers of insulating material only.
- A second model on the copper of an earlier state of this layout, without the losses of the terminals, gives 96 degC at 50 A in still air at 25 degC, and 128 degC with FETs at the upper limit of on-resistance. With a heat sink of 1.75 K/W to air at 40 degC, 75 A lead to 101 degC with FETs at that limit; 100 A lead to 138 degC with typical FETs and to thermal runaway with FETs at the limit. With 1.0 K/W, 100 A lead to 124 degC with FETs at the limit. The table above is for a preliminary layout and air at 25 degC. None of these figures is a rating.

### Temperature with the losses of the terminals

The figures above leave out the contact loss of ST3 and ST5. This model includes it and uses the copper of this layout, for the bare board in the open. All figures are calculated, not measured:

| Cooling | Terminal contact | First limit reached at | By | Terminals ST3, ST5 reach 125 degC at | FET lands reach 175 degC at |
|---|---|---|---|---|---|
| None, still air 25 degC | 0.2 mOhm | 40 A to 45 A | Socket ST2, 80 degC | 47 A to 53 A | 51 A to 57 A |
| None, still air 25 degC | 1 mOhm | 35 A to 38 A | Socket ST2, 80 degC | 40 A to 42 A | 46 A to 50 A |
| 1.75 K/W to air at 40 degC | 0.2 mOhm | 69 A to 76 A | Socket ST1, 80 degC | 78 A to 86 A | 90 A to 101 A |
| 1.75 K/W to air at 40 degC | 1 mOhm | 51 A to 54 A | Socket ST1, 80 degC | 56 A to 58 A | 74 A to 79 A |
| 1.0 K/W to air at 40 degC | 0.2 mOhm | 82 A to 90 A | Socket ST1, 80 degC | 92 A to 100 A | 107 A to 119 A |
| 1.0 K/W to air at 40 degC | 1 mOhm | 59 A to 61 A | Socket ST1, 80 degC | About 62 A | 86 A to 91 A |

The lower current holds for FETs at the upper limit of on-resistance (1.33 times typical), the higher one for typical FETs. Assumptions:

- The copper of all four layers as filled on this layout, 0.25 mm grid, one temperature through the thickness.
- 11 W/(m2 K) to air on both sides. With 8 or 14 instead, the currents move by about 12 % without a heat sink and by about 7 % with one.
- Heat sink metal from x 8 mm to 90 mm and y 24 mm to 62 mm; K/W is the total from the copper to the air, with the insulating pad. The metal that the pad allows is smaller, so the figures with a heat sink are slightly optimistic in this respect.
- All contact heat of the terminals goes into the board and none into the cables, which is pessimistic. No loss in the sockets.
- Limits: terminals 125 degC (7464000 datasheet p. 1), sockets ST1 and ST2 80 degC (operating temperature in the maker's drawing FCR7350, revision of 2018-06-13; the product sheet gives none), FETs 175 degC junction (datasheet p. 2).

**Copper.** From a curve fit of the IPC-2152 chart, 100 A need 19.3 mm2 for a rise of 20 K, that is 69 mm of width on four layers of 70 um, and 9.4 mm2 for 40 K, 34 mm. The chart ends at 30 A, so these are extrapolated. The drain areas meet the first figure. The strip that brings +HV_OUT from the lower FET row to the terminal does not; it is 10 mm (6.8 mm on layer 2) wide, short, and cooled by the areas at its ends. Its section is about 2.6 mm2, 39 A/mm2 at 100 A. The source bars beside the shunt do not meet it either: 1.3 mm2 for about 47 A, where the formula asks for 5.1 mm2. The model above includes both. At 100 A the FETs carry 14.9 A to 18.4 A each (16.7 A on average), and the copper loses about 8 W at 80 degC.

**Vias.** A 0.3 mm via with a 25 um barrel carries 2.3 A and a 0.4 mm via 2.7 A for a rise of 20 K. Highest load per via: at 100 A, 3.1 A in a 0.4 mm via at the shunt and 2.8 A in a 0.3 mm via at TR12 (calculated). The highest loads are above the 20 K figure. All vias are filled with resin and capped (IPC-4761 type VII), because hundreds of them lie in the solder lands of the FETs, the shunt, R4, R18 and U36.

**Shunt.** 1 mm of copper across the full pad width on four layers has 0.012 mOhm, 12 % of the shunt. The sense connections therefore start at the inner edge of the pads.

## Current measurement and trip levels

U6 has a gain of 50 (INA240A2) and its reference inputs on 3.3 V and ground, so its output rests at 1.65 V:

    CURRENT = 1.65 V + I x 0.1 mOhm x 50 = 1.65 V + I x 5 mV/A

| Current | CURRENT |
|---|---|
| -100 A | 1.15 V |
| 0 A | 1.65 V |
| +100 A | 2.15 V |

**Hard limit.** The current is measured and compared on the high-voltage side. The trip signal crosses the barrier twice: through U15 to the fault latch and through U14 back to the gates. The delays of comparator, isolator, logic and driver add to the times below.

| Direction | Comparator | Threshold | Current |
|---|---|---|---|
| Positive | U8 | 3.3 V (U10) | (3.300 - 1.650) / 0.005 = **+330 A** |
| Negative | U4 | 3.3 V x R16 / (R16 + R17) = 3.3 x 1 / 34 = 0.097 V | (0.097 - 1.650) / 0.005 = **-311 A** |

The input filters (1 kOhm, 1 nF) have a time constant of 1 us. The gate charge of the twelve FETs is 12 x 164 nC = 1.97 uC (datasheet p. 3); at the 4 A that the driver guarantees (BM61S41RFV datasheet p. 11) it takes about 0.5 us to remove. The current goes on rising during this time by V / L per second, so the peak depends on the inductance of the source and the load. 588 A pulsed is allowed per FET (datasheet p. 2).

**Adjustable limit**, on the low-voltage side. The set-point amplifier U40 gives

    I_SOLL1 = 1.65 V x (1 + 242 Ohm / Rg)     242 Ohm = R73 + R70

where Rg is the parallel connection of the resistors that SW1 (tens) and SW2 (units) select. 5 mV correspond to 1 A.

| Switch position | Rg | Set point above 1.65 V | Current |
|---|---|---|---|
| SW2 = 1 | 80.4 kOhm | 4.97 mV | 0.99 A |
| SW2 = 2 | 40.2 kOhm | 9.93 mV | 1.99 A |
| SW2 = 4 | 20.0 kOhm | 19.97 mV | 3.99 A |
| SW2 = 8 | 10.0 kOhm | 39.93 mV | 7.99 A |
| SW1 = 1 | 8.04 kOhm | 49.66 mV | 9.93 A |
| SW1 = 2 | 4.02 kOhm | 99.33 mV | 19.87 A |
| SW1 = 4 | 2.00 kOhm | 199.65 mV | 39.93 A |
| SW1 = 8 | 1.00 kOhm | 399.30 mV | 79.86 A |
| 99 | | 493.86 mV | 98.8 A |

The error of the resistor values is 0.7 % or less. The accuracy of the trip is set by OC1: its signal crosses the barrier with an offset of 1.65 V, so 1 % of gain change shifts the trip by 3.3 A. The datasheet (p. 3) gives a linearity of 0.25 % and a drift of 0.005 % per K, typical, and 0.15 % per K maximum: up to 5 A for 10 K. The second half of U41 mirrors the set point about 1.65 V for the negative direction, so the limit holds both ways. The switches have 16 positions: A to F also work, and F F would set 165 A. Only 0 to 9 are meant to be used.

The filter R104 / C58 (1.5 kOhm, 220 nF) and the delay R90 / C57 (1.5 kOhm, 220 nF) each have a time constant of 0.33 ms. The adjustable limit is therefore slower than the hard limit, on purpose.

**Linear optocoupler OC1.** The servo current is CURRENT / 22 kOhm and the LED current is this divided by the servo gain K1 = 0.005 / 0.009 / 0.015 (minimum, typical, maximum; VOA300 datasheet p. 3).

| Current | Servo current | LED current, K1 typical | LED current, K1 minimum |
|---|---|---|---|
| -100 A | 52 uA | 5.8 mA | 10.5 mA |
| 0 A | 75 uA | 8.3 mA | 15.0 mA |
| +100 A | 98 uA | 10.9 mA | 19.5 mA |

U13 must sink this current. Its short-circuit current is 21 mA typical at 5.5 V (MCP6V31U datasheet p. 4). A coupler with K1 at its minimum leaves almost no margin at +100 A and above. The hard limit does not depend on this path.

**Calibration range.** The transfer gain K3 of the VOA300 lies between 0.765 and 1.181 for the whole series (datasheet p. 3). The trimmers P1 to P3 correct for it and must be set before use. With P1 at its lower end and K3 = 0.851, a set point of +99 A acts at about +224 A:

| Path | Needed resistance | Range on the board | K3 that can be trimmed |
|---|---|---|---|
| Current, P1 | 22.0 kOhm / K3 | 20 kOhm plus 0 to 10 kOhm | 0.733 to 1.100 |
| Voltages, P2 and P3 | 43.6 kOhm / K3 | 41.2 kOhm plus 0 to 10 kOhm | 0.852 to 1.058 |

OC1 to OC3 are ordered in the bins E and F, with K3 from 0.851 to 1.061 (datasheet p. 2 and p. 3). The current path covers this range. The voltage paths miss it by 0.3 % at the upper end and 0.1 % at the lower end, which is less than the tolerance of the resistors.

## Voltage measurement

The dividers R6 and R7 have a ratio of 200:1 and 50 MOhm. After the buffer, 33 kOhm sets the servo current of the coupler; on the low-voltage side 43.6 kOhm turns it back into a voltage. Full scale is 3.3 V for 500 V:

    500 V / 200 = 2.5 V;  2.5 V / 33 kOhm = 75.8 uA;  75.8 uA x 43.6 kOhm = 3.3 V   (K3 = 1)

| Input voltage | Buffer | Measured signal | LED current, K1 typical |
|---|---|---|---|
| 400 V | 2.00 V | 2.64 V | 6.7 mA |
| 430 V | 2.15 V | 2.84 V | 7.2 mA |
| 500 V | 2.50 V | 3.30 V | 8.4 mA |

One step of the 16-bit ADC with its 3.3 V reference is 50 uV, that is 7.6 mV of line voltage or 10 mA of line current. This is resolution, not accuracy.

**Voltage-present LEDs.** Threshold 5 V x R29 / (R29 + R21) = 5 x 1 / 40 = 0.125 V at the divider, that is 25 V on the line. **A dark LED does not prove that the line is free of voltage.** The LEDs are supplied from the 12 V input: without it they are dark at any line voltage. They blink; a dark moment is normal.

## Pre-load

| Check | Threshold | Time |
|---|---|---|
| Short circuit | U_OUT / U_IN > R50 / (R50 + R51) = 4.7 / 51.7 = 9.1 % | R42 x C32 = 22 ms time constant, nominal 25 ms |
| Load capacitance | U_OUT / U_IN > R53 / (R53 + R54) = 390 / 437 = 89.2 % | R43 x C33 = 220 ms time constant, nominal 250 ms |

The nominal times are those the reference states. The exact time depends on the switching threshold of the Schmitt inverter U19.

Largest load capacitance with R4 alone, for a load that draws no current: 1 - exp(-t / RC) = 0.892 at 250 ms gives RC = 112 ms and **C = 34 uF**. A resistor of 3.3 kOhm between ST1 and ST2 halves the resistance and doubles the capacitance. A load that already draws current during the start must have clearly more than 27.4 kOhm, even without any capacitance, or the voltage never reaches 89.2 % (calculated). Rule: no load during the start.

**Resistor R4** at 430 V:

| Case | Power | Energy | Datasheet limit (D2TO35 p. 4, energy curve) |
|---|---|---|---|
| Output shorted | 56 W | 1.4 J until the check at 25 ms | About 2.7 J for 10 ms, more for longer pulses |
| Output just above 9.1 % | 46 W | 11.6 J until the check at 250 ms | About 11 J at 100 ms; the curve ends there |
| Charging 34 uF | Falls from 56 W | 3.1 J | Inside the curve |

The continuous rating is 35 W at a case temperature of 25 degC, and 3.5 W on the test board of the datasheet (p. 1). R4 therefore relies on the time limit of the sequencer. Leave time to cool between repeated starts: with at least 12 s between two attempts the average power stays below 1 W even when every attempt ends at the 250 ms check.

## Gate drive

- The supply of U14 on the high-voltage side is set to 10 uA x 1.8 MOhm = 18 V (R13, U1). Its recommended range is 16 V to 24 V (BM61S41RFV datasheet p. 9), and the FETs allow 20 V in either direction (p. 2) and are specified at 12 V.
- Lock-out: the driver switches off below 14.1 V to 14.9 V and releases at 14.6 V to 15.4 V (BM61S41RFV datasheet p. 11).
- Each switching event moves 1.97 uC. C11 (33 uF) falls by 0.06 V. The average current is nil, because the switch operates once per start or trip.
- INA of U14 has an internal pull-down (p. 11), so the switch stays open while the logic side has no signal.
- TR13 is driven by the emitter of OC4 and held off by R32 (10 kOhm).

## Isolated supplies

**Oscillator U20** (SE555Q datasheet p. 8): R34 = 1 kOhm, R35 = 10 kOhm, C30 = 330 pF.

    tH = 0.693 x 11 kOhm x 330 pF = 2.52 us     tL = 0.693 x 10 kOhm x 330 pF = 2.29 us     f = 208 kHz

**Coupling.** Each leg has two 100 nF capacitors in series, 50 nF. A capacitor that carries a direct current I on average loses charge each cycle, which lowers the rectified voltage. V is the bridge voltage, taken as 11.5 V for a 12 V input less the drop of D25 and of the driver. VF is taken as 0.65 V, the typical value at 0.5 A (SS1FH10 datasheet p. 2).

| | HV1 (bridge rectifier) | HV2 (voltage doubler) |
|---|---|---|
| No-load voltage | V - 2 VF = 10.2 V | 2 V - 4 VF = 20.4 V |
| Drop from the coupling capacitors | I / (4 f x 25 nF) = 48 Ohm x I | 2 I / (f x 50 nF) = 192 Ohm x I |
| Load at 400 V, +100 A, typical | About 15 mA, mainly OC2 and OC3 | About 16 mA, mainly OC1 (10.9 mA), U6 and U15 |
| Rectified voltage under load | About 9.5 V | About 17.3 V |
| Needed | 7 V at U5 (ZXTR2105F datasheet p. 1) | 18 V plus the dropout voltage of U1 for full regulation; 16 V recommended and 15.4 V to start at U14 |

HV1 has margin. **HV2 does not reach full regulation in this estimate.** U1 then works as a pass element and the gate supply falls below 18 V, to the rectified voltage less the dropout. Little or nothing is left above the lock-out of U14. The bias voltage across the ceramic capacitors lowers their capacitance and makes the drop larger; the light load before the first start makes it smaller. This property comes from the reference design. With K1 of OC1 at its minimum the load is about 24.6 mA and the rectified voltage 15.7 V; with a dropout of U1 of 1 V to 1.5 V this is inside the lock-out range of U14 (14.1 V to 14.9 V). Each volt missing at the 12 V input costs 2 V. This is not solved in this revision. Do not use high current before the supply has been measured under load.

The suppressors D5, D6 and D7 (TPSMP11A) break down between 10.5 V and 11.6 V (datasheet p. 2). They limit the no-load voltage of each rail and can conduct already at a 12 V input. The input range of 12.0 V to 12.6 V is a rule: below it the +18 V supply loses more, above it the suppressors take more power. There is no input voltage at which they are sure not to conduct: with the drops assumed above (0.5 V and 2 VF) D6 begins at about 12.3 V, with the lower drops of a light load (estimated, 1.0 V in total) at about 11.5 V. The upper limit therefore follows from the power: at 12.6 V, D6 takes up to (11.6 V - 10.5 V) / 48 Ohm = 23 mA or 0.24 W, D5 and D7 about half of that each; at 15 V D6 takes about 0.8 W (calculated). The datasheet allows 2.5 W on an ideal heat sink at 75 degC (p. 1) and gives no figure for a board like this one. U20 is recommended for up to 15 V and is damaged above 18 V (SE555Q datasheet p. 3). The calculated input current is about 0.1 A, below 0.2 A without a controller.

## 5 V supply

U36, equations from the SiC46x datasheet p. 11 and p. 12:

| Quantity | Calculation | Result |
|---|---|---|
| Output voltage | 0.8 V x (1 + 47 / 9.09), R67 parallel to R69 = 9.09 kOhm | 4.94 V |
| Switching frequency | 4.94 V / (1.9E-10 x 47 kOhm) | 553 kHz |
| Inductor ripple at 12 V input | (12 - 4.94) x 4.94 / (12 x 553 kHz x 10 uH) | 0.53 A peak to peak |
| Current limit | 240 / 62 = 3.9 A valley, plus half the ripple | 4.1 A average |
| Soft start | 22 nF x 0.8 V / 5 uA (p. 9) | 3.5 ms |

The regulator is rated 2 A. L1 allows 3 A for heating and 7 A before saturation (IHLP-2525CZ-01 datasheet). The phase margin with 10 uH and the compensation of the reference has not been simulated.

## Transient suppression

D1 and D3 are 1.5SMC510A (datasheet p. 2):

| Type | Stand-off | Breakdown, minimum | Clamping voltage |
|---|---|---|---|
| 1.5SMC480A (reference) | 408 V | 456 V | 658 V at 2.28 A |
| **1.5SMC510A (used)** | **434 V** | **485 V** | **698 V at 2.15 A** |
| 1.5SMC540A | 459 V | 513 V | 740 V at 2.03 A |

The FETs allow 750 V. 698 V leaves 52 V, but only up to 2.15 A. When a current of 100 A or more is turned off, the energy in the line inductance (L x I^2 / 2) exceeds what D1 and D3 and the snubber (50 nF, 20 Ohm) can take, and the FETs go into avalanche. The datasheet gives 316 mJ for a single pulse per FET (p. 2), at a much lower current of 6.5 A. One suppressor absorbs at most about 2 J in a 10/1000 us pulse at 25 degC and about 1.3 J at 75 degC (calculated from the 1500 W and the waveform of the datasheet, p. 1 and p. 4). While it clamps, the source goes on feeding it. The snubber does not help at high current: 50 A x 20 Ohm = 1000 V.

**Condition of use: more than 2 A may be switched off at 400 V only with a capacitor at the input.** Without it no inductance of source and cable can be allowed at 50 A, 100 A or the hard trip. The capacitor sits directly at ST3 and ST4, film type, 500 V DC or more. It covers only current that flows from ST3 to ST5. For reverse current from a source at ST5 the same rule applies at ST5 and ST4, where the capacitor counts as load capacitance (34 uF at most together with the load, with R4 alone). The pre-load does not work in this direction. Its size, calculated, with L the inductance of source and cable:

    C = L x I^2 / (55 V)^2

| Current switched off | Capacitor for each uH of source and cable |
|---|---|
| 50 A | 0.83 uF |
| 100 A | 3.3 uF |
| 330 A (hard trip) | 36 uF |

This keeps the capacitor below 485 V, where D3 begins to conduct, starting from 430 V. The inductance between the capacitor and the board is not covered: keep the leads as short as possible and measure the voltage across the switch. First tests must start at low voltage and low current.

The capacitor has two dangers. A short circuit at the output rises faster: by 430 V / L during the delay of the hard trip, with 1 uH about 430 A in each microsecond, on top of 330 A. The delay has not been measured; its calculated parts add up to about 2 us. And it stores energy: 1000 uF at 430 V hold 92 J. It needs its own fixed discharge resistor, its own pre-charge and a fuse; see [Safety](../README.md#safety) for the discharge.

## Pulse load of the small resistors

R18, R38 and R39 are inside the limits of the pulse graphs. R1 and R2 are outside above about 130 V/us, R36 and R37 above about 90 V/us. The pulse graphs begin at 1 us; shorter pulses are compared with the value at 1 us.

Calculated from the circuit values, limits read from the pulse graphs of the makers (about +/-20 %). Circuit and values are those of the reference. None of this has been measured.

| Part | Path | Load | Limit | Edge up to which the limit is kept |
|---|---|---|---|---|
| R1, R2 (CMA 0204, 10 Ohm) | C1 and C2 in series, 50 nF, 20 Ohm | Sudden step of 430 V: 430 / 20 = 21.5 A, 4.6 kW and 2.3 mJ each. At 430 V/us: 13.6 A, 1.8 kW each | About 450 W, 6.7 A | 6.7 A / 50 nF = 130 V/us |
| R36, R37 (MMU 0102, 10 Ohm) | Source node, coupling capacitors, drivers, HV ground: 50 nF in total | 430 V/us: 21 A in total, 1.1 kW each | About 50 W, 2.2 A each | 4.4 A / 50 nF = 90 V/us |
| R38, R39 (MMA 0204, 1 Ohm) | Same path | 430 V/us: about 115 W each | About 900 W for 1 us | About 2800 V/us; about 600 V/us if the low-voltage ground and the HV ground are both connected to earth |
| R18 (MMA 0204, 1 Ohm) | Gate charge of twelve FETs, driver 0.45 to 0.67 Ohm typical | 18 V / 1.45 to 1.67 Ohm = 11 A to 12 A, 120 W to 150 W, about 10 uJ, at every switching edge | About 900 W for 1 us | The load does not depend on the edge. Inside the limit |

`melfprof.pdf` in this repository covers the MMU and MMA types. The CMA type has its own datasheet, which is not in the repository.

The edge speed of the switch on this board is not known. Measure it on the first board, at low voltage first, before any test at fault current.

## Insulation co-ordination

| Basis | Value |
|---|---|
| Standard | IEC 60664-1, table numbers of the 2020 edition |
| Voltage used for the distances | 450 V DC (400 V nominal, never above 430 V) |
| Pollution degree | 2 |
| Board material | FR-4, material group IIIa |
| Altitude | Up to 2000 m |
| Overvoltage category | II, rated impulse voltage 4 kV (Table F.1). Category III would need 6 kV and 5.5 mm clearance: the board is not suitable for it |

| Between | Insulation | Clearance | Creepage | Source |
|---|---|---|---|---|
| Low voltage and all high-voltage nets | Basic | 3.0 mm; copper areas 4.5 mm | 4.5 mm | Table F.2 at 4 kV; Table F.5, 4.0 mm at 400 V and 5.0 mm at 500 V |
| Mid-points of the coupling capacitors and either side | Half of the barrier | 2.25 mm | 2.25 mm | Two gaps in series make 4.5 mm |
| +HV_IN, +HV_OUT, source node, HV ground, pre-load and snubber nodes | Functional | 2.25 mm | 2.25 mm | Table F.5, printed wiring, 2.0 mm at 400 V and 2.5 mm at 500 V |
| High-voltage copper and the board edge | | 1.0 mm | | Design choice. An enclosure must keep its own distance |
| High-voltage copper and the wall of a mounting hole | | 2.9 mm | | Design choice, clears an M3 screw head |

The table values were not read in the text of the standard itself while this board was made. Check them against the standard before you rely on them.

Values at 450 V are interpolated linearly. The same distances apply on the inner layers. The rules are in `efuse400v.kicad_dru` and apply to the net classes. The lands of the capacitor mid-points are on layer 4. Seen from above, the areas of both sides keep about 2 mm from them on layers 2 and 3; on layer 1 they come closer than 1 mm, with more than 1 mm of laminate between. KiCad does not check distances between different layers. Two rule areas therefore keep low-voltage copper off every layer of the high-voltage side, and the other way round.

High-voltage nets of different potential lie above each other. Where only 0.20 mm of prepreg separates them, this prepreg is the insulation for up to 430 V. It is functional insulation and has not been tested:

| Layers | Nets | Area |
|---|---|---|
| 1 over 2 | +HV_OUT over HV ground | 60 mm2 |
| 1 over 2 | +HV_IN over the pre-load node | 40 mm2 |
| 1 over 2 | +HV_OUT over the source node and its signals | 28 mm2 |
| 1 over 2 | Pre-load node over the source node and its signals | 7 mm2 |
| 1 over 2 | +HV_IN over HV ground | 6 mm2 |
| 1 over 2 | Tab of R4 over the source node | 4 mm2 |
| 3 over 4 | +HV_IN over the supply and signal of the temperature sensor U51 | 1 mm2 |

No low-voltage copper lies above or below high-voltage copper; the smallest distance seen from above is over 4.5 mm. No high-voltage net lies below the line "HAZARDOUS VOLTAGE ABOVE THIS LINE" on any layer. On the bottom, however, the four mid-point nets of the coupling capacitors (C19 to C22, C26 to C29) reach about 3 mm below it, into the control side (y 100.4 mm from the top edge). They take the potential of the high-voltage side if a capacitor fails: the strip beside the line is not safe to touch either.

Drain to source of the TOLL land pattern is 2.40 mm.

Parts across the barrier:

| Part | Creepage of the part | Tracking index (material group) | Needed at 450 V | Gap of the lands |
|---|---|---|---|---|
| U15 Si8620BD-B-IS | 8.0 mm nominal, 7.6 mm certified | 600 (I) | 2.25 mm | 7.25 mm |
| OC4 VOMA617A | 5 mm | 175 (IIIa) | 4.5 mm | 5.1 mm |
| OC1 to OC3 VOA300, option 9 | 8 mm | 400 (II) | 3.2 mm | 8.0 mm |
| U14 BM61S41RFV | 8.1 mm | over 400 (II) | 3.2 mm | 8.2 mm |
| C19 to C22, C26 to C29, two in series | About 3.3 mm each | Ceramic | 2.25 mm each | 3.3 mm each |

The creepage on the body of a part depends on the material group of the part, the creepage on the board on that of FR-4. No isolation slot is needed with these parts.

**What the calculation supports**

- The distances on the board are drawn to the values for basic insulation at 450 V DC, pollution degree 2, overvoltage category II, and the isolators and optocouplers were chosen by datasheet for it. None of this has been tested. Reinforced insulation would need 9.0 mm creepage; the board does not have it.
- **The barrier as a whole is not proven as basic insulation.** The coupling capacitors are 1 kV ceramic types, not class Y. They are tested at 120 % of their rated voltage, so even two in series that share equally are not shown to hold the impulse voltage of 4 kV. How they share is not known.
- **The low-voltage side must therefore be treated as hazardous** wherever it can be touched. Connect it to protective earth and also place it behind additional insulation. Class Y capacitors would be needed to claim basic insulation.
- Each isolated supply couples 100 nF across the barrier. A 450 V step of the source node moves 45 uC (10 mJ) into the low-voltage ground.

**How the rules were tested.** They were run in KiCad 10.0.6 on a test board with pads at known distances. The rules reported the pair that was
too close and stayed silent for the sufficient one. The test board is not part of this repository; the table gives the distances needed to repeat the test.

| Case | Distance | Limit | Result |
|---|---|---|---|
| Low voltage to HV1 | 4.40 mm / 4.60 mm | 4.5 mm creepage | actual 4.4000 mm / no report |
| Low voltage to HV2 | 2.90 mm / 3.10 mm | 3.0 mm clearance | actual 2.9000 mm / no clearance report |
| +HV_IN to source node | 2.20 mm / 2.30 mm | 2.25 mm both | actual 2.2000 mm / no report |
| Lands 3.30 mm apart, slot 1.0 x 6.0 mm / 1.0 x 8.0 mm | around the slot | 4.5 mm creepage | actual 3.5080 mm / no report |
| Same, slot as an oval unplated hole | around the slot | 4.5 mm creepage | actual 3.4527 mm / no report |
| SOIC-8 lands without slot / with slot 1.0 x 8.0 mm | 3.0 mm | 4.5 mm creepage | actual 3.0000 mm / no report |
| Filled area around a land, barrier / functional | 4.505 mm / 2.255 mm | 4.5 mm / 2.25 mm | no report |

The rule for the area LV_SIDE was not tested on that board; its mirror image HV_SIDE was. Distances on this board:

| Pair | Required | Smallest on the board |
|---|---|---|
| Low voltage to all high-voltage nets, creepage | 4.5 mm | 4.80 mm |
| Low voltage to all high-voltage nets, clearance (copper areas: 4.5 mm required) | 3 mm | 4.80 mm |
| Mid-points of the coupling capacitors | 2.25 mm | 2.25 mm |
| +HV_IN to other high-voltage nets | 2.25 mm | 2.25 mm |
| +HV_OUT to other high-voltage nets | 2.25 mm | 2.25 mm |
| Pre-load nodes | 2.25 mm | 2.25 mm |
| HV ground to source node domain | 2.25 mm | 2.25 mm |
| High-voltage copper to the board edge | 1 mm | 1.00 mm |
| High-voltage copper to the wall of a mounting hole | 2.9 mm | 2.90 mm |

### Test of the barrier

The insulation has not been tested. Test it before use. The voltage, times and limits below are rules, set by the 1 kV rating of the coupling capacitors.

- **Not more than 1000 V DC, for 60 s, once per board.** No AC test and no test at a higher voltage: a usual test voltage for basic insulation destroys the coupling capacitors.
- Disconnect everything. Join all pins of ST6 and ST7 on one side. Join ST3, ST4, ST5 and the test pad XTP3 (source node) on the other. Never apply a test voltage between ST3, ST4 and ST5: D1 and D3 conduct from 485 V.
- Limit the current to 1 mA. Raise the voltage from zero within about 10 s, and hold it. The current must settle and must not rise; more than 10 uA after 60 s is a failure.
- **The barrier stays charged to the test voltage:** about 200 nF, 0.1 J at 1000 V (calculated). Lower the voltage to zero, then join the two groups for 10 s through 10 kOhm or more, rated 1000 V DC, and measure between them before you touch the board or remove the links.
- The test finds gross faults: a wrong part, solder, flux or damage across the barrier. It does not prove basic insulation, does not show the 4 kV impulse level and says nothing about ageing.
- It does not find a single shorted coupling capacitor, because the other one of the pair then holds the voltage. Check each of C19 to C22 and C26 to C29 for a short with an ohmmeter before and after.
- After a passed test the low-voltage side is still to be treated as hazardous.
- **Pad of the heat sink, after mounting.** Heat sink not yet connected to earth. Join ST3, ST4, ST5, XTP3 and all pins of ST6 and ST7, so that the coupling capacitors, D1 and D3 do not see the test voltage. Apply 1000 V DC for 60 s between this group and the heat sink, current limited to 1 mA; more than 10 uA after 60 s is a failure (rules). Lower the voltage to zero, discharge and measure as above. Then connect the heat sink to protective earth and check the connection with an ohmmeter. This test finds gross faults only; it does not show the 4 kV impulse level.
- Only the trained persons named at the top of these notes may make these tests. Keep everyone else away, and do not touch the board, the links or the heat sink while the tester is connected.

## Deviations from the reference design

The reason for every deviation is given with its source: a datasheet, a calculation, the reference drawing or the layout.

**D1. R34, 100 Ohm to 1 kOhm.** The timing note in the reference (2.52 us high, 2.29 us low, 200 kHz) is only reached with 1 kOhm. With 100 Ohm the discharge transistor of U20 would carry about 118 mA from the 12 V supply.

**D2. C64, 10 nF, added** from the control pin of U20 to ground, as in the application figure of the SE555Q datasheet.

**D3. C65, 4.7 uF, added** at the output of U1. The LT3080 needs at least 2.2 uF with a series resistance of 0.5 Ohm or less. In the reference only C11, at the gate driver, meets this.

**D4. U38 (ADS8866).** Analog supply from 5 V to 3.3 V: the recommended range is 2.7 V to 3.6 V (p. 1) and the absolute maximum 4 V (p. 5). Reference capacitor C48 from 1 uF to 10 uF, supply capacitor CX47 1 uF (p. 4).

**D5. I2C bus at 3.3 V.** R71, R72, R66, R68 and the bus supply of U30 go to +3V3 instead of +5 V. The inputs of the DAC may exceed its 3.3 V supply by 0.3 V only (MCP4725 p. 3). The EEPROM U39 runs from 3.3 V as well.

**D6. U43 (DG449).** Supply from 5 V to 12 V, through R110 (100 Ohm) with CX48 as bypass. The single-supply range is 7 V to 36 V (p. 1). A 3.3 V control signal is enough at this supply: the input threshold is 2.4 V (p. 4).

**D7. R109, 4.7 Ohm, added** in series with the boot capacitor C38 of U36. The datasheet recommends 4.7 Ohm or more for the SiC463 and SiC464 (p. 2).

**D8. D1 and D3, 1.5SMC480A to 1.5SMC510A.** See [Transient suppression](#transient-suppression). This sets the limit of 430 V.

**D9. R58, 47 kOhm to 62 kOhm.** The valley current limit falls from 5.1 A to 3.9 A. The datasheet advises not to go above twice the rated current of 2 A (p. 12).

**D10. R111 to R119, 100 kOhm, added** so that no logic input floats without a controller: the "on" signal from the controller (R111, pull-up), the three address lines of the multiplexer (R112 to R114) and five unused pins of the I/O expander (R115 to R119).

**D11. Pin numbers.** ZXTR2105F, REF3133, VOMA617A and CDMV2512 use the pin numbers of their datasheets. The reference numbers these pins in its own way. The connections are the same.

**D12. Shunt R5 with four pads,** two for the current and two for the amplifier, so that the separate sense connection is part of the netlist and of the rule check.

**D13. Annotations corrected.** From the resistor values the pre-load thresholds are 9.1 % and 89.2 % (the reference prints 10.7 % and 84 %) and the voltage-present LEDs switch at 25 V (the reference prints 50 V).

**D14. U35, TSZ122 to OPA2188.** The amplifier runs from +5 V and -5 V, 10 V in total. The absolute maximum of the TSZ122 is 6 V (p. 3).

**D15. L1, 22 uH to 10 uH.** The IHLP-2525CZ-01 series ends at 10 uH. The ripple is 0.53 A.

**D16. U37 pin 12 connected to `MEAS_TEMP`.** The drawing of the reference leaves a gap in this wire on sheet 6. The intention is clear.

**D17. Parts replaced.** ST1 and ST2: Cliff FCR7350R instead of 24.243.2, for which no public datasheet was found. T1 and T2: Wuerth 430476085716, 12 mm, without separate button caps; both with a public datasheet. U3, U19, U31 and U33: SN74LVC3G14DCUR instead of TC7WZ14FK. U17, U18, U24 and U25: 74VHC02MTCX instead of 74VHC02FT. The logic parts have the same function and pin numbers. U39: the same EEPROM in an SOP-J8 package without exposed pad.

**D18. U15, Si8620BB in SOIC-8 to Si8620BD-B-IS in wide-body SOIC-16.** The lands of the SOIC-8 package are closer than the 4.5 mm that the barrier needs on the board. The wide package leaves 7.25 mm. The function is the same.

**D19. U43 ground pins, R86 and CX48 on `AGND`** instead of `GND`, because they sit in the analog area. The two grounds are joined at the net tie NT1.

**D20. OC1 to OC3 as VOA300-EF-X019T.** The order code selects the transfer-gain bins E and F, K3 = 0.851 to 1.061 (datasheet p. 2 and p. 3). R100 goes from 22 kOhm to 20 kOhm and R101 and R102 from 43 kOhm to 41.2 kOhm. With the resistors of the reference a part with K3 above 1.00 (current) or 1.01 (voltages) could not be calibrated.

**D21. C66, 100 nF, added** from pin 1 (VCIN) of U36 to ground, 2.3 mm from the pin. The SiC46x datasheet (p. 22, layout step 2) asks for a capacitor close to this pin.

**D22. R38 and R39 in MELF size 0204** (MMA02040C1008FB300) instead of 0102, for a higher pulse rating at the same value. R1 and R2 keep the size of the reference, as a carbon-film pulse type (CMA02040X1009GB300). R28, R36 and R37 keep the size 0102. See [Pulse load of the small resistors](#pulse-load-of-the-small-resistors).

**D23. R18 in MELF size 0204** (MMA02040C1008FB300) instead of 0102, and on the top side, because the bottom side has no room for the larger body. The calculated load is 120 W to 150 W at each switching edge; the pulse graph allows about 15 W for the size 0102 and about 900 W for 1 us for the size 0204.

### Details of the capture

These points differ from the drawing of the reference without changing its function, or name parts that the drawing leaves open. They carry no number.

- CX41 and CX47 follow the supply pins of U30 and U38 from +5 V to +3V3 (with D5 and D4).
- The unused pins of U15 are tied to the ground of their own side, as its datasheet allows: 2, 6 and 8 to `GND_HV2`; 10, 11 and 15 to `GND`.
- U36: pins 28, 29 and 30 (ground, input and power ground pads) are connected. The symbol of the reference does not draw them.
- U22, U23 and U39: the symbols of the reference show an exposed pad as pin 9. The chosen packages have none.
- R4 uses the pins 1 and 3. Its tab, pin 2, is isolated from the resistor and connected to nothing.
- Order codes: R5 is WSLP3921L1000FEA, R6 and R7 are CDMVAF50M0J2000DEB.
- C31, the bypass capacitor of U22, sits on the top side beside pin 6 of U22. The circuit is the same.

Kept as in the reference although it could be argued: one gate resistor for twelve FETs; suppressors D5 to D7 close to the voltage of their rails; slow RC edges into inputs of U25 and U26 that have no Schmitt trigger.

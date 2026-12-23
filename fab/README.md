# 400 V DC eFuse r1.0: fabrication and assembly data

Data issue 2, generated on 2026-12-23 with KiCad 10.0.6 from `efuse400v.kicad_pcb` and `efuse400v.kicad_sch` in this repository.

Changed against data issue 1: only texts in the fabrication and assembly notes, as text and in the drawings (area for break-off tabs, voltage check after a discharge, sentence on the net tie NT1), and in this file. The Gerber, drill, netlist, job, BOM and placement files are the same as in issue 1.

> **DANGER: 400 V DC CAN KILL. THIS BOARD HAS NEVER BEEN BUILT OR TESTED.**
> - The control side (12 V, buttons, switches, header) is **NOT safely isolated** from the 400 V side. Treat it as live; connect it to protective earth and also cover it with additional insulation.
> - **No current is a proven rating.** 100 A is the aim of the reference design, not a rating of this board.
> - Read the [safety notice](../README.md#safety) before you connect it.

**Status: fabrication data complete and checked as described below. Never built, never tested.** The highest voltage the design allows is 430 V DC, by calculation.

## Ordering

**Bare boards.** Upload [`efuse400v-fabrication.zip`](efuse400v-fabrication.zip) as it is. It holds the Gerber and drill files, the netlist, and the fabrication notes as text and as a drawing. The notes state every requirement and answer the usual engineering questions in advance.

On the order form, choose:

| Option | Value |
|---|---|
| Layers | 4 |
| Size | 90 mm x 150 mm |
| Thickness | 1.6 mm |
| Material | FR-4, Tg 150 degC or higher, comparative tracking index (CTI) 175 or higher |
| Outer copper | 2 oz (70 um) |
| Inner copper | 2 oz (70 um) |
| Smallest track and gap | 0.2 / 0.15 mm |
| Smallest hole | 0.3 mm |
| Via process | All 1665 vias filled with resin and capped (IPC-4761 type VII), also called POFV |
| Surface finish | ENIG |
| Solder mask, legend | Green, white |
| Impedance control | No |
| Press-fit holes | Yes, 36 holes: drill 1.60 mm +0 / -0.03, finished 1.475 +/- 0.05 mm |
| Electrical test | 100 % |
| Delivery | Single boards, no V-score |
| Order number or marks | None, or on the bottom legend of the low-voltage part |

Five points need care. The notes list six points for the fabricator to confirm (section 7):

- **Inner copper and stackup.** The default for inner layers is 0.5 oz. This board needs 2 oz on all four layers. The capabilities page offers 2 oz inner copper but publishes no stackup for it. The notes give the stackup that the design assumes (prepreg 0.20 mm, core 0.90 mm, prepreg 0.20 mm): let the fabricator confirm it before production.
- **Filled and capped vias.** 635 vias lie in the lands of the FETs, the shunt and other power parts. Left open they would drain the solder. The option is often called "via-in-pad, plated over" (POFV). It applies to the vias only: component holes and press-fit holes stay open. On the capabilities page it is the default from 6 layers up, for holes of 0.15 mm to 0.55 mm. For this 4-layer board it is an option that has to be ordered and confirmed; the vias of 0.30 mm and 0.40 mm are inside the range.
- **Press-fit holes.** **A standard plated-hole tolerance does not meet the specification of the terminals.** It is +0.13 / -0.08 mm in the capability table below; the terminals need +/- 0.05 mm, a drill of 1.60 mm and 25 um to 60 um of copper in the hole. The finished diameter decides. With a hole of 1.60 mm it needs about 38 um to 60 um of copper, with 1.57 mm about 23 um to 60 um (calculated). 25 um alone is not enough in a hole of 1.60 mm. Order the press-fit option by naming the holes in the order remark, and have the fabricator confirm them in writing before production.
- **Copper in the holes.** The page gives 18 um on average. The terminals need 25 um to 60 um, and the current figures of the vias assume 25 um. Ask for 25 um minimum in all holes, and for what the finished diameter needs in the press-fit holes.
- **Tracking index.** The insulation distances assume CTI 175 or higher. No CTI was found on the capabilities page: ask for confirmation.

In the remark field write:

> 4 layers, 2 oz finished copper on ALL layers including inner. Stackup per efuse400v-fab-notes.txt: prepreg 0.20 mm (at least 2 sheets, 0.20 mm minimum after pressing), core 0.90 mm: please confirm before production. 36 PRESS-FIT holes (ST3, ST4, ST5): drill 1.60 +0/-0.03 mm, finished 1.475 +/-0.05 mm, copper up to 60 um as needed for the finished diameter, not filled: please confirm. All 0.30 and 0.40 mm vias resin-filled and capped (IPC-4761 type VII): please confirm. Copper in all holes 25 um minimum: please confirm. FR-4 Tg 150 or higher, CTI 175 or higher: please confirm. Solder mask webs of 0.15 mm may be left out: please confirm printed or left out. Nets AGND and GND are joined on purpose at NT1 (bottom, X 75.1 Y 14.0). Single boards, no V-score. No added copper except where the notes allow it.

**Assembly.** Send [`efuse400v-assembly.zip`](efuse400v-assembly.zip) as well. It holds the BOM, the placement files, the paste layers, the assembly drawing and the assembly notes. The three power terminals are pressed in after soldering, which not every assembler offers. The assembly drawing is the binding reference for the designators and the orientation of the parts: 160 of the 348 fitted parts have no designator on the board.

**Parts to order early.** Seen on 2026-12-22 at Digi-Key; check again before ordering.

| Part | Reference | Situation |
|---|---|---|
| BM61S41RFV-CE2 | U14 | The manufacturer lists it as not recommended for new designs. It is the part the specification names. The similar BM61M41RFV-CE2 is no equal replacement: its under-voltage lock-out is much lower |
| CDMVAF50M0J2000DEB | R6, R7 | No distributor listing found: ask Vishay |
| INA240A2QDRQ1, SE555QS-13, IXDF604SIA, PI4IOE5V6416Q2LEX | U6, U20, U22 and U23, U30 | No stock, delivery dates from March 2027 to May 2028. For U30, PI4IOE5V6416LEX, the version the specification names, was in stock (same package and supply range, -40 to 85 degC; its own datasheet was not read) |
| SIHD2N80E-GE3, OPA2188AIDR, DG449DS-T1-E3 | TR13, U35, U43 | Not in stock, 16 to 45 weeks |
| 220AMA16R | SW1, SW2 | 2 pieces in stock, 17 weeks |
| 1.5SMC510A-M3/57T | D1, D3 | 17 weeks |
| GRM21BR61H475KE51L | capacitors 4u7 / 50 V | No stock, in stock at LCSC |

## Contents

The two folders hold the files of the two archives, unpacked. The paste layers and the outline are in both.

| Path | Content |
|---|---|
| `fabrication/efuse400v-*_Cu.*` | The 4 copper layers. `.gtl` is layer 1, `.g1` layer 2, `.g2` layer 3, `.gbl` layer 4 |
| `fabrication/efuse400v-*_Mask.*`, `efuse400v-*_Silkscreen.*`, `efuse400v-*_Paste.*` | Solder mask openings, legend and paste, top and bottom |
| `fabrication/efuse400v-Edge_Cuts.gm1` | Board outline |
| `fabrication/efuse400v-PTH.drl`, `efuse400v-NPTH.drl` | Plated and non-plated holes |
| `fabrication/efuse400v-drill-report.txt` | Hole counts by size |
| `fabrication/efuse400v.d356` | IPC-D-356 netlist for the electrical test |
| `fabrication/efuse400v-job.gbrjob` | Gerber job file: layer list and stackup |
| `fabrication/efuse400v-fab-notes.txt` | **Fabrication notes**: requirements, stackup, holes, answers to the usual questions, points to confirm |
| `fabrication/efuse400v-fab-drawing.pdf` | The notes and the drill maps as a drawing |
| `assembly/efuse400v-bom.csv` | Bill of materials: 98 lines, 348 parts, each with a manufacturer part number |
| `assembly/efuse400v-top-pos.csv`, `efuse400v-bottom-pos.csv` | Component placement |
| `assembly/efuse400v-*_Paste.*`, `efuse400v-Edge_Cuts.gm1` | Paste layers and outline for the stencil |
| `assembly/efuse400v-assembly-notes.txt` | **Assembly notes** |
| `assembly/efuse400v-assembly-drawing.pdf` | Reference designators and the notes |

The Gerber files are RS-274X in mm. Their attributes are written as comments, so the files hold no X2 commands. Gerber, drill and placement files share one origin, the bottom left corner of the board.

## How the data was checked

**1. Design rules.** KiCad 10.0.6 with the zones refilled: 0 errors, 0 unconnected items, 0 differences between board and schematic. The rules include the creepage and clearance values between the voltage domains, see the [design notes](../docs/design-notes.md#insulation-co-ordination). A second refill leaves the board file unchanged. Checks that are off in the project, by default in KiCad 10 or because they do not concern fabrication: `footprint_filters_mismatch`, `track_not_centered_on_via`, `tuning_profile_track_geometries`. Switched on in a copy, they report 10 x `track_not_centered_on_via`. Warnings: 0.

**2. The Gerber files carry the netlist.** The nets were rebuilt from the 4 copper Gerber files and the plated drill file alone, with a Gerber reader that is independent of KiCad, and compared with the IPC-D-356 netlist: 2876 test points: 2870 on 239 nets and the six fiducials without a net.

- Split nets: none.
- Joined nets: `AGND and GND`. The schematic intends one joint, the net tie NT1 between `AGND` and `GND`.
- Plated holes without copper on a layer: none.
- Copper that belongs to no net: none.

**3. Checks a fabricator runs on incoming data**, made on the Gerber and drill files at 0.017 mm per pixel.

| Check | Result |
|---|---|
| Gap between different nets | smallest 0.13 mm, with a tolerance of 0.03 mm; the exact figure is in the table below |
| Copper to copper of the same net (slots, notches) | 48 narrow notches under 0.15 mm, the narrowest about 0.07 mm; all open at one end, no enclosed opening. Closing them changes no net |
| Copper width | narrower than 0.13 mm: none; narrower than 0.18 mm: none |
| Annular ring | ring under 0.13 mm: none; ring under 0.23 mm: 2663 (vias, ring 0.15 mm as designed; counted on every layer) |
| Hole wall to copper of another net | smallest 0.34 mm |
| Non-plated hole to copper | more than 0.6 mm |
| Hole to hole, wall to wall | smallest 0.30 mm |
| Copper to board edge | closer than 0.38 mm: none; closer than 0.95 mm: two low-voltage vias, at 0.80 mm and 0.90 mm |
| Solder mask | one opening exposes two nets: the solder jumper JP1, as intended; smallest web 0.28 mm on the top, 0.13 mm on the bottom (tolerance 0.03 mm; the exact figure is in the table below) |
| Legend | none on solder mask openings, none outside the board |
| Paste | none outside copper or solder mask openings |

**4. Plot variants.** Plotted without aperture macros: 11 of 11 layers give the same picture. Plotted with X2 attributes: 11 of 11 files have the same drawing commands.

These checks compare the data with the design and with the limits of the process. They do not show that the circuit works or that its insulation holds.

## Against a published capability table

The limits were read from the fabricator's own page, the JLCPCB [capabilities page](https://jlcpcb.com/capabilities/pcb-capabilities), on 2026-12-22. They are the values for multilayer boards, for 2 oz copper where the page gives one. The figures of this board come from KiCad's rule checker, or from the board and Gerber files where the checker has no such rule.

| Feature | Published limit | This board |
|---|---|---|
| Layers, copper | outer 1 oz or 2 oz, inner 0.5 oz, 1 oz or 2 oz | 4 layers, 2 oz on all layers |
| Track and gap, 2 oz | 0.15 / 0.15 mm | track 0.2 mm, gap 0.15 mm on the outer layers and 0.201 mm on the inner layers |
| Tracks of the same net side by side | 0.25 mm | side by side: none under 0.25 mm; 13 track steps with a notch of 0.20 mm to 0.22 mm between copper of one net, above the smallest gap of 0.15 mm |
| Via hole and pad | hole 0.15 mm or more, pad 0.10 mm larger than the hole (0.15 mm preferred) | hole 0.3 mm, pad 0.3 mm larger |
| Via hole to hole | 0.2 mm | 0.3 mm |
| Filled and capped vias | hole 0.15 to 0.55 mm; an option on 4 layers | 0.30 mm and 0.40 mm |
| Component hole to hole | 0.45 mm | 0.509 mm |
| Annular ring of component holes | 0.254 mm at 2 oz | 0.3 mm |
| Hole wall to copper of another net | via 0.2 mm; component hole 0.28 mm to tracks, 0.3 mm on inner layers | via holes 0.338 mm, component holes 0.5 mm, on inner layers 0.351 mm |
| Non-plated hole to copper | 0.2 mm | more than 0.6 mm |
| Smallest non-plated hole | 0.5 mm | 1.2 mm |
| Plated slot | 0.35 mm wide, in another place of the page 0.5 mm; length at least twice the width | none on the board |
| Copper to routed edge | 0.2 mm | low voltage 0.80 mm (one via), high voltage 1.00 mm |
| Pad to track | 0.1 mm for 1 oz; no value for 2 oz, so the gap of 0.15 mm was used | 0.2 mm |
| SMD pad to pad | 0.15 mm | 0.15 mm |
| Smallest SMD pad | 0.25 x 0.25 mm | shortest side 0.30 mm |
| Solder mask opening to track | 0.09 mm | 0.2 mm to tracks of other nets; the openings have the size of the pads |
| Solder mask web | 0.20 mm at 2 oz, any colour | 0.15 mm between the lands of U3, U19, U26, U31, U32, U33, U36, U38, U43 |
| Legend | lines 0.15 mm, text 1.0 mm high | text 1 mm high with 0.15 mm lines; thinnest line of any kind 0.15 mm |
| Legend to pad | 0.15 mm | 0.15 mm or more to every mask opening |
| Plated holes, tolerance | +0.13 / -0.08 mm | enough for all holes except the press-fit holes |
| Press-fit holes | +/- 0.05 mm, 0.55 to 2.0 mm, multilayer boards with ENIG, named in the order remark | finished 1.475 +/- 0.05 mm, drill 1.60 mm, 36 holes |

21 limits were checked with the rule checker; the solder mask webs, the legend lines, the smallest lands and the tracks of one net separately. Tighter than the published values: solder mask webs of 0.15 mm (limit 0.20 mm) between the lands of U3, U19, U26, U31, U32, U33, U36, U38, U43; 48 narrow notches between copper of one net, the narrowest about 0.07 mm (gap limit 0.15 mm); 13 track steps with a notch of 0.20 mm to 0.22 mm between copper of one net (limit for tracks of one net 0.25 mm). The fabrication notes name these places. On the limit, not above it: copper gap on the outer layers 0.15 mm, gap between SMD pads 0.15 mm, legend text height 1 mm, legend text lines 0.15 mm. The fabricator is asked to leave out mask webs that he cannot print. He may fill the notches.

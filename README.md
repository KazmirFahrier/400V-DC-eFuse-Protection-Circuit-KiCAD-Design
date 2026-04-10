# 400V DC eFuse Protection Circuit — KiCAD Design

> ⚠️ **Work in Progress** — This project is actively under development.

A KiCAD-based PCB and schematic design for a **400V DC Electronic Fuse (eFuse) protection circuit**. The circuit provides intelligent, fast-acting protection for high-voltage DC systems against overcurrent and fault conditions — a more reliable, electronically controlled alternative to mechanical fuses.

---

## Overview

This project implements a hierarchical schematic design and PCB layout for a 400V DC eFuse using industry-standard components. The design follows a reference specification (`EFUSE_400V_V1.0`) and is structured to demonstrate professional PCB design workflows in KiCAD v6.

**Typical applications:**
- Battery management systems (BMS)
- Industrial DC power supplies
- Renewable energy systems (solar, storage)
- High-voltage DC distribution panels

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| **KiCAD v6** | Schematic capture and PCB layout |
| **Custom Symbol Libraries** (`.kicad_sym`) | Component symbols for non-standard ICs |
| **Custom Footprint Libraries** (`.kicad_mod`) | PCB footprints for all components |

---

## Key Components

| Component | Part Number | Function |
|-----------|-------------|----------|
| Power Stage | SIC464ED-T1-GE3 | Power regulation / gate driver |
| Current Sense Amplifier | INA240A2QDRQ1 | Overcurrent detection |
| ADC | ADS8866IDGS | Analog-to-digital conversion |
| Digital Isolator | SI8620BB-B-IS | Galvanic isolation |
| I/O Expander | PI4IOE5V6416LEX | Digital I/O expansion |
| Timer IC | SE555QS-13 | Frequency / timing control |
| Temperature Sensor | TMP05ARTZ-REEL7 | Thermal monitoring |
| Analog Switch | DG449DS-T1-E3 | Signal switching |
| ROM / Logic | BM61S41RFV-CE2 | Logic control |
| Op-Amp | VOMA617A-X001T | Voltage reference / signal conditioning |

---

## PCB Specifications

| Parameter | Value |
|-----------|-------|
| Board Dimensions | 90mm × 150mm |
| Design Tool | KiCAD v6 |
| Schematic Structure | Hierarchical (7 sheets) |
| Validation | ERC + DRC (in progress) |

---

## Repository Structure

```
task 5/
├── task 5 footprints.pretty/       # Central footprint library (21 footprints)
│   └── *.kicad_mod
├── ul_ADS8866IDGS/                 # ADC component library
├── ul_BM61S41RFV-CE2/              # ROM/logic component library
├── ul_INA240A2QDRQ1/               # Current sense amp library
├── ul_SE555QS-13/                  # Timer IC library
├── ul_SI8620BB-B-IS/               # Digital isolator library
├── PI4IOE5V6416LEX (1)/            # I/O expander component
├── VOMA617A-X001T/                 # Op-Amp component
├── TMP05ARTZ-REEL7/                # Temperature sensor component
├── DG449DS-T1-E3/                  # Analog switch component
├── BM61S41RFV-CE2_Library.kicad_sym
├── PI4IOE5V6416LEX_Library.kicad_sym
├── IXDF604SIA_Library.kicad_sym
├── SIC464ED-T1-GE3_Library.kicad_sym
├── EFUSE_400V_V1.0_SDT_2022-03-27.PDF   # Reference schematic template
├── EFUSE_400V_V1.0_PCB_2022-03-27.PDF   # Reference PCB layout template
└── KiCAD 400V DC eFuse protection.pdf   # Project specification
```

---

## Progress

- [x] Project research and component selection
- [x] Component datasheets gathered
- [x] Custom KiCAD symbol libraries created (9 components)
- [x] Custom KiCAD footprint libraries compiled (21 footprints)
- [x] Centralized footprint library organized
- [x] Reference schematic and PCB templates reviewed
- [ ] Main KiCAD project file (`.kicad_pro`) created
- [ ] Hierarchical schematic built (7 sheets)
- [ ] Component symbols imported and placed
- [ ] ERC (Electrical Rule Check) passed
- [ ] PCB layout completed (90mm × 150mm)
- [ ] Power tracks routed (wider than signal tracks)
- [ ] Ground planes added (top + bottom layers)
- [ ] DRC (Design Rule Check) passed
- [ ] Final design review

---

## Getting Started

### Prerequisites
- [KiCAD v6](https://www.kicad.org/download/) or later

### Setup
1. Clone this repository
2. Open KiCAD and load the project file (`.kicad_pro`) — *coming soon*
3. Add `task 5 footprints.pretty/` to your KiCAD footprint library path
4. Add the `*_Library.kicad_sym` files to your KiCAD symbol library path
5. Open the schematic editor to view the hierarchical design

---

## Author

**Kazmir Fahrier**
- GitHub: [@KazmirFahrier](https://github.com/KazmirFahrier)
- LinkedIn: [kazmir-fahrier](https://www.linkedin.com/in/kazmir-fahrier)

---

*This project is part of a portfolio demonstrating hardware design skills using professional EDA tooling.*

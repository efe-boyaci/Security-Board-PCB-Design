# Security Board PCB Design

# Embedded Control & Power Interface PCB Design (Altium Designer)

![Project Status](https://img.shields.io/badge/Status-Component%20Placement%20%26%20Pre--Routing-yellow)
![Tool](https://img.shields.io/badge/EDA%20Tool-Altium%20Designer-blue)

## Overview
This repository presents a multi-block embedded control and power switching PCB developed during my 1-month Hardware R&D internship at **DMY Elektronik** (Jan–Feb 2025). The board integrates microcontroller-based logic (**STM32F103C8T6**), wireless connectivity (**ESP32-WROOM-32**), relay switching outputs, AC/DC power conditioning, and a detachable/isolated sensor sub-section.

> **Project Scope & Current State:** This work represents an initial hardware design and component placement draft. Due to the 20-working-day internship schedule (which also included separate power electronics simulation tasks) and the lack of an active Altium Designer license after the internship ended, the final PCB routing, DRC/DFM cleanup, and fabrication output generation were not completed.

---

## Visual Preview

| 2D PCB Layout (Pre-Routing / Ratsnest) | 3D Component Placement & STEP Integration |
| :---: | :---: |
| ![2D Layout](https://github.com/efe-boyaci/Security-Board-PCB-Design/blob/f8efaf78d15cfd2aced1d90b0d8a2f8b2734c2c2/docs/2D%20PCB%20Layout) | ![3D View]([assets/pcb_3d_view.png](https://github.com/efe-boyaci/Security-Board-PCB-Design/blob/f8efaf78d15cfd2aced1d90b0d8a2f8b2734c2c2/docs/3D%20PCB%20View.png)) |

---

## Completed Engineering Workflow
Following standard PCB development stages in **Altium Designer**, the completed tasks include:

1. **Project & Custom Library Setup:** Created the project structure along with dedicated schematic symbol libraries (`.SchLib`) and PCB footprint libraries (`.PcbLib`) for required components.
2. **3D Mechanical Modeling Integration:** Linked 3D STEP models to custom and standard footprints to verify physical clearances, component heights, and connector orientations.
3. **Full Schematic Capture:** Designed and wired the complete schematic architecture covering power input/rectification, MCU & RF modules, relay drivers, USB/programming headers, and sensor interfaces.
4. **Netlist Transfer & Functional Block Placement:** Imported components into the PCB editor and grouped them by functional blocks (power stage, relay outputs, digital control, wireless module, and sensor section) while reviewing manufacturing output/variant settings.

---

## Pending Steps & Planned Design Improvements
If continued toward fabrication, the following engineering tasks are required to finalize the board:

* **Full Signal & Power Routing:** Complete remaining unrouted connections (*ratsnest*), prioritizing high-current switching loops, relay traces, and ground plane stitching.
* **High-Voltage Creepage & Clearance:** Enforce proper isolation spacing and physical separation barriers between the mains/rectifier section and low-voltage digital logic.
* **RF / Antenna Keep-Out Optimization:** Relocate or orient the `ESP32-WROOM-32` module near the board edge with a copper-free keep-out zone beneath the antenna to prevent signal attenuation.
* **Mechanical & DFM Cleanup:** Finalize placement of off-board components (`R21`, `R22`, `C?`), add mounting holes, resolve silkscreen overlaps, and run full Design Rule Checks (DRC) prior to Gerber export.

---

## Repository Structure
```text
├── assets/
│   ├── pcb_2d_layout.png      # 2D board layout showing functional block placement
│   └── pcb_3d_view.png        # 3D render with integrated component STEP models
└── README.md

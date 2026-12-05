# USB-C MicroSD Card Reader (STM32 + SPI)

A fully custom, from-scratch USB-C MicroSD Card Reader. This project uses an STM32F103C8T6 microcontroller to interface with a MicroSD card via SPI and present it to a host computer as a standard USB Mass Storage Device (MSC).

## 🚀 Project Overview
This project is a major step in my hardware engineering portfolio, transitioning from simple power regulation to high-speed data routing and complex microcontroller integration. The goal was to design a compact, functional card reader from scratch.

## ⚙️ Hardware Architecture
*   **MCU:** STM32F103C8T6 (LQFP-48) - Arm Cortex-M3.
*   **Connector:** USB-C 16-Pin (GCT USB4105) with 5.1kΩ CC pull-downs.
*   **Power:** AMS1117-3.3V LDO Regulator (SOT-223) with 10µF filtering.
*   **Storage:** MicroSD Card Socket (SPI Mode).
*   **Clock:** 8MHz External Crystal with 20pF load capacitors.
*   **Programming:** 4-pin SWD Header (SWDIO, SWCLK, 3.3V, GND).

## 🛠️ Design Process
1.  **Schematic Capture:** Designed in KiCad. Verified with Electrical Rules Check (ERC).
2.  **PCB Layout:** 2-layer board. The width is strictly constrained to 8.6mm at the connector end for USB-C compliance. 
3.  **Signal Integrity:** 
    *   USB D+ and D- routed as a differential pair.
    *   1.5kΩ pull-up on D+ for USB Full-Speed detection.
    *   Solid GND copper pour on the bottom layer (B.Cu) to reduce noise and provide a return path.
    *   Keepout zone respected under the MicroSD card slot.
4.  **Design Rules Check (DRC):** Fully verified, 0 errors, 0 unconnected items.

## 📦 Repository Structure
*   `/` : KiCad Schematic (.kicad_sch), PCB Layout (.kicad_pcb), and Project files.
*   `/Gerbers` : Manufacturing files (zipped and ready for JLCPCB).
*   `/Images` : 3D renders of the final PCB.

## 🚧 Roadmap
- [x] Schematic Design (0 ERC Errors)
- [x] PCB Layout (0 DRC Errors)
- [x] Gerber Generation
- [ ] PCB Manufacturing (JLCPCB)
- [ ] Firmware Development (C - STM32 USB MSC implementation)

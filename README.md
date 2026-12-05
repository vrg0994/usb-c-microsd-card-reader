📝 Project Overview
This is my second custom Printed Circuit Board, designed entirely from scratch in KiCad. The purpose of this board is to create a functional, compact USB-C MicroSD card reader. It serves as a major step in my hardware journey, transitioning from simple power regulation to high-speed data routing, USB protocol integration, and complex microcontroller layout.

⚙️ Technical Specifications
Input Voltage: 5V DC (via USB-C)

Output Voltage: 3.3V DC (via AMS1117 LDO)

Main Component: STM32F103C8T6 (LQFP-48 package) ARM Cortex-M3 Microcontroller

Storage Interface: MicroSD Card Socket (SPI Mode)

USB Interface: USB-C 16-Pin Receptacle (Full-Speed USB 2.0)

Clock: 8MHz External Crystal with 20pF load capacitors

Board Layers: 2-Layer (Top Copper + Bottom Copper GND Pour)

Dimensions: 8.6mm x 45mm (USB-C standard width)

📐 Design Files
Source: The /Hardware folder contains all KiCad source files.

Manufacturing: The /Gerbers folder contains the zipped files ready to be sent to a manufacturer.

Design Check (DRC): 0 Errors, 0 Unconnected Items.

Design Check (ERC): 0 Errors, 0 Warnings.

🖼️ Design Preview
(Insert your 3D render image here, just like you did for Board 0)

🛠️ Tools Used
KiCad 10.0 (Schematic Capture & PCB Layout)

🚀 Future Plans
This board is the next step toward my ultimate goal of designing a custom Flight Controller. The immediate next step is to write the C firmware for the STM32 to implement USB Mass Storage Class (MSC), allowing the computer to read the MicroSD card. Future plans also include moving to 4-layer boards for better signal integrity.

🚀 Final Steps before you commit to GitHub:
Copy this exact text into your 
README.md
 file in the 
usb-c-microsd-card-reader
 repository.

Upload your 3D render to the /Images folder and link it in the README where it says 
*(Insert your 3D render image here...)*
.

Make sure your KiCad files are in /Hardware and your Gerbers are in /Gerbers.

Once it looks like your Board 0 page, send me the link! Then it's time for JLCPCB.


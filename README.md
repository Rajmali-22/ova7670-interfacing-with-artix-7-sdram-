# OV7670 Camera Interface with Artix-7 & SDRAM

This project implements a live video streaming system using an **OV7670 Camera Module**, an **Artix-7 FPGA (XC7A35T)**, and on-board **SDRAM** for frame buffering. The output is displayed on a VGA monitor at 640x480 resolution.

## Hardware Requirements
*   **FPGA Board:** [EDGE Artix-7 FPGA Development Board](https://allaboutfpga.com/product/edge-artix-7-fpga-development-board/)
*   **Camera:** OV7670 Camera Module (connected to PMOD/Header)
*   **Display:** VGA Monitor
*   **Memory:** On-board SDRAM (used as a circular buffer to synchronize camera and VGA clock domains)

## Features
*   **Live Stream:** Real-time 640x480 @ 60Hz VGA output.
*   **Frame Buffering:** Uses SDRAM to prevent tearing and allow for clock domain crossing between the Camera PCLK (variable) and VGA Clock (25MHz).
*   **Image Controls:**
    *   **Key 0:** Increase Brightness
    *   **Key 1:** Decrease Brightness
    *   **Key 2:** Increase Contrast
    *   **Key 3:** Decrease Contrast
*   **Status Indicators:**
    *   **LED 1 & 2 ON:** Camera initialization successful.
    *   **LED 0 & 3 ON:** FIFO Overflow (debugging).

## Key Technical Improvements
This version of the project includes critical fixes for the EDGE Artix-7 board:
*   **Clock Reset Logic:** Correctly inverted and connected the Active-Low `rst_n` (Button M6) to the Active-High `RESET` inputs of the DCM (Clock Wizards).
*   **VGA FSM Fix:** Resolved a state-machine deadlock caused by duplicate case labels.
*   **RGB Mapping:** Implemented proper bit-truncation to map 16-bit **RGB565** (from SDRAM) to the 12-bit **RGB444** VGA hardware on the board.

## Pin Mapping (EDGE Artix-7)
| Signal | Pin |
|--------|-----|
| System Clock (50MHz) | N11 |
| Reset (Active Low) | M6 |
| VGA R[3:0] | E16, F13, F12, D15 |
| VGA G[3:0] | H11, E15, F15, D16 |
| VGA B[3:0] | G14, H13, H12, G12 |
| VGA HS / VS | F14 / H16 |

## How to Run
1.  Open the project in **Xilinx Vivado (2024.2 or later)**.
2.  Add the source files in `angelo.srcs/sources_1/imports/src/`.
3.  Add the constraint file in `angelo.srcs/constrs_1/new/constarin.xdc`.
4.  Run **Synthesis**, **Implementation**, and **Generate Bitstream**.
5.  Program the FPGA and connect the OV7670 camera and VGA cable.

## Credits
Based on the original implementation by [Angelo Jacobo](https://github.com/AngeloJacobo/FPGA_OV7670_Camera_Interface). Specialized for the EDGE Artix-7 board.

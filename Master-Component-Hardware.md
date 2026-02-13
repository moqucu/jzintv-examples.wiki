# Master Component Hardware

The Intellivision Master Component is built around the CP-1610 CPU and several specialized support chips from General Instruments.

---

## Component Overview

| Part | Description | Notes |
| :--- | :--- | :--- |
| **CP-1610** | CPU | 16-bit microprocessor. |
| **RA-3-9600** | System RAM | 352 words of 16-bit memory; interfaces CPU and STIC. |
| **AY-3-8900** | STIC | Standard Television Interface Circuit; generates display signals. |
| **RO-3-9503** | Graphics ROM | 2048 x 8-bit ROM for built-in character patterns. |
| **AY-3-8914** | Sound Chip | PSG with 3 tone channels and 2 I/O ports for controllers. |
| **AY-3-8915** | Color Processor | Converts STIC output to NTSC signals. |

---

## CPU Bus Protocol (BDIR/BC2/BC1)

The CPU bus is time-multiplexed. The bus phase is determined by three control lines:

| BDIR | BC2 | BC1 | Mnemonic | Name | Description |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 0 | 0 | 0 | `NACT` | No Action | Bus is idle. |
| 0 | 0 | 1 | `ADAR` | Address to Reg | Device responds with address for next access. |
| 0 | 1 | 0 | `IAB` | Int. Addr to Bus | Assert Interrupt or RESET vector. |
| 0 | 1 | 1 | `DTB` | Data To Bus | Read cycle: device puts data on bus. |
| 1 | 0 | 0 | `BAR` | Bus to Addr Reg | CPU asserts address; devices latch it. |
| 1 | 0 | 1 | `DW` | Data Write | Initial phase of a write cycle. |
| 1 | 1 | 0 | `DWS` | Data Write Strobe| Data is latched into external RAM. |
| 1 | 1 | 1 | `INTAK`| Int. Acknowledge | CPU begins interrupt processing. |

---

## Cartridge Port Pinout (44-pin)

| Pin | Name | Description | Pin | Name | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `GND` | Ground | 2 | `GND` | Ground |
| 3 | `~MSYNC` | Master Sync | 4 | `CBLNK` | Character Blank |
| 5 | `DB7` | Data Bit 7 | 6 | `Ext. AUDIO`| External Audio In |
| 10 | `MCLK` | Master Clock | 12 | `RESET` | System Reset |
| 14 | `SR1` | STIC Timing | 30 | `~BUSAK` | Bus Acknowledge |
| 43 | `Vcc` | +5V Power | 44 | `GND` | Ground |

*(Pins 15-29 and 31-35 carry remaining Data Bus bits DB0-DB15)*

---

## NTSC Timing Parameters

| Parameter | Measurement |
| :--- | :--- |
| **STIC Clock** | 3.579545 MHz |
| **CP-1600 Clock** | 894.886 kHz (STIC/4) |
| **Scanlines/Frame** | 262 (192 Active) |
| **Frame Rate** | 59.92 Hz |
| **Cycles/Frame** | 14934 (Display Off) |
| **Scanline Duration** | 57 CPU cycles |
| **Bus Copy Window** | 3780 - 3790 cycles (during VBLANK) |

---
*Technical reference originally documented by Joe Zbiciak.*

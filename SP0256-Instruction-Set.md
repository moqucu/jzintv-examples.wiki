# SP-0256 Instruction Set

The SP-0256 Speech Processor uses a specialized instruction set to update LPC (Linear Predictive Coding) coefficients for its 12-pole IIR filter.

---

## Architecture Overview
- **Digital Filter Core:** Impulse/noise generator, 12-pole filter, and coefficient registers.
- **Microsequencer:** 16-bit PC, single-level stack, and mode/repeat registers.

### Filter Core Registers
| Register | Size | Purpose |
| :--- | :--- | :--- |
| **Repeat** | 6 bits | Repeat counter for the current frame. |
| **Pitch** | 8 bits | Pitch period (0 = Noise). |
| **Amplitude** | 8 bits | 3-bit exponent, 5-bit mantissa. |
| **B0 - B5** | 8 bits | Filter "B" coefficients. |
| **F0 - F5** | 8 bits | Filter "F" coefficients. |

---

## Instruction Set Quick Reference

| Opcode | Mnemonic | Description |
| :--- | :--- | :--- |
| `0000` | `RTS`/`SETPAGE` | Return from subroutine or set the PAGE register (upper 4 bits of address). |
| `0001` | `LOADALL` | Load all parameters at full 8-bit precision. |
| `0111` | `JMP` | Jump to 12-bit address (relative to current PAGE). |
| `1000` | `SETMODE` | Set MODE bits (MM) and Repeat MSBs (RR). |
| `1001` | `DELTA_9` | Delta update (2s complement) for Amplitude, Pitch, and 5-6 coefficients. |
| `1011` | `JSR` | Jump to Subroutine. |
| `1111` | `PAUSE` | Silent pause (varying length). |

---

## MODE Register
The `MODE` bits control the data format following various instructions:
- **Bit 0:** Controls whether certain coefficients are zeroed.
- **Bit 1:** Controls interpolation register loading.

---
*Reverse Engineered by Joe Zbiciak and Frank Palazzolo.*

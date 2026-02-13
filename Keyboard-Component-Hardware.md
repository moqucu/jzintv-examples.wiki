# Keyboard Component Hardware

The Keyboard Component turns the Intellivision into a dual-CPU system by adding a **6502 CPU** and shared 10-bit RAM.

---

## Architecture

- **CPU:** 6502 (operating in parallel with the CP-1610).
- **Shared RAM:** 16K x 10-bit memory.
    - **Master Side:** Maps to `$8000 - $BFFF`.
    - **6502 Side:** Maps to `$0000 - $3FFF` (lower 8 bits) and `$4000 - $7FFF` (upper 2 bits).
- **Video Controller:** TMS9927 (Mapped at `$40C0 - $40CF` on the 6502 side).
- **ROM:** 8KB Monitor/BASIC ROM at `$C000 - $DFFF`.

---

## 6502 Memory Map (Partial)

| Address | Description |
| :--- | :--- |
| `$0000 - $3FFF` | Shared RAM (Lower 8 bits). |
| `$4000 - $4007` | Miscellaneous Peripherals. |
| `$4006` | Vertical Retrace Toggle. |
| `$40C0 - $40CF` | TMS9927 Display Controller. |
| `$C000 - $DFFF` | Monitor and BASIC ROM. |
| `$FFFx` | Remapped RESET/IRQ/NMI Vectors. |

---

## Entry Points and Subroutines (6502)

| Address | Function |
| :--- | :--- |
| `$C000` | Main Entry. |
| `$C1E1` | Set default ISR vector. |
| `$DFD2` | Block fill with zero. |
| `$DFE0` | Block move. |

---

## Display Buffer Rows (6502 Side)
The display is organized into 24 rows:
- **Row 0:** `$B800 - $B827`
- **Row 1:** `$B840 - $B867`
- ...
- **Row 23:** `$BDC0 - $BDE7`

---
*Technical reference documented by Joe Zbiciak.*

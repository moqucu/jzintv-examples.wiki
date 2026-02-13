# Entertainment Computer System (ECS)

The ECS module adds bankswitched ROM, additional RAM, a second PSG, and keyboard support to the Intellivision.

---

## Memory Layout

### ROM Banks
The ECS provides bankswitched 4K ROMs at the following locations:
- `$2000 - $2FFF` (Bank 1)
- `$7000 - $7FFF` (Bank 0)
- `$E000 - $EFFF` (Bank 1)

**Bankswitching:** Perform a write of `$xA5y` to location `$xFFF` to select page `y` (0-15) for range `$x000-$xFFF`.

### RAM
- **8-bit RAM:** `$4000 - $47FF`. (Note: `$4000-$403F` is usually unused as it aliases the STIC).

### Peripherals
- **Second PSG:** `$00F0 - $00FF`.
- **UART (Cassette/Printer):** `$00E0 - $00E3`.
    - `$E0`: Status Byte (Bit 0=Read ready, Bit 1=Write OK).
    - `$E1`: Data R/W Port.
    - `$E2`: Config (Bit 4=Cassette motor relay).

---

## ECS Keyboard Matrix
The keyboard is active only if bits 7 and 6 of `$00F8` are set to `0,1` (placing PSG I/O into output mode for scanning).

| $FE bits | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | Left | `,` | N | V | X | Space | - | - |
| **1** | `.` | M | B | C | Z | Down | - | - |
| **2** | `;` | K | H | F | S | Up | - | - |
| **3** | P | I | Y | R | W | Q | - | - |
| **4** | Esc | 9 | 7 | 5 | 3 | 1 | - | - |
| **5** | 0 | 8 | 6 | 4 | 2 | Right | - | - |
| **6** | Enter | O | U | T | E | Ctrl | - | - |
| **7** | - | L | J | G | D | A | Shift | - |

---
*Technical reference documented by Joe Zbiciak and John Dullea.*

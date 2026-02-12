# STIC Reference

The **Standard Television Interface Circuit (STIC)** (AY-3-8900) provides all display functions and the machine's primary timebase.

## Features Overview
- **Resolution:** 159 x 96 visible pixels (on a slightly larger field).
- **MOBs:** 8 Movable Objects with programmable shape, color, magnification, and collision.
- **Background:** 20 x 12 matrix of 8x8 cards.
- **Modes:** Color Stack, Colored Squares, and Foreground/Background.

---

## Color Palette
The STIC has a 16-color palette divided into **Primary** and **Pastel** sets.

| ID | Primary Set | ID | Pastel Set |
|:---|:---|:---|:---|
| 0 | Black | 8 | Grey |
| 1 | Blue | 9 | Cyan |
| 2 | Red | 10 | Orange |
| 3 | Tan | 11 | Brown |
| 4 | Dark Green | 12 | Pink |
| 5 | Green | 13 | Light Blue |
| 6 | Yellow | 14 | Yellow-Green |
| 7 | White | 15 | Purple |

---

## STIC Registers
Registers are accessible only during **VBLANK** or when the display is blanked.

| Address | Description |
|:---|:---|
| `$0000 - $0007` | MOB X-position |
| `$0008 - $000F` | MOB Y-position |
| `$0010 - $0017` | MOB Attributes |
| `$0018 - $001F` | MOB Collision status |
| `$0020` | Display Enable |
| `$0021` | Mode Select (Read = Color Stack, Write = FGBG) |
| `$0028 - $002B` | Color Stack (0-3) |
| `$002C` | Border Color |
| `$0030` | Horizontal Delay |
| `$0031` | Vertical Delay |
| `$0032` | Border Extension |

---

## Movable Objects (MOBs)

### X Register (`$0000 + MOB#`)
- **Bits 0-7:** X Coordinate (0-255). 0 = Disabled.
- **Bit 8:** Interaction (INTR).
- **Bit 9:** Visibility (VISB).
- **Bit 10:** X-Size (0=8px, 1=16px).

### Y Register (`$0008 + MOB#`)
- **Bits 0-6:** Y Coordinate (0-127).
- **Bit 7:** Vertical Resolution (YRES). 0=8x8, 1=8x16.
- **Bit 8:** Y-Size 2 (Magnify Y x2).
- **Bit 9:** Y-Size 4 (Magnify Y x4).
- **Bit 10:** X-Flip.
- **Bit 11:** Y-Flip.

### Attribute Register (`$0010 + MOB#`)
- **Bits 0-2:** Foreground Color bits 0-2.
- **Bit 3:** Foreground Color bit 3 (or Card bit 0).
- **Bits 4-11:** Card Number.
- **Bit 12:** GRAM/GROM Select.
- **Bit 13:** Priority (0=In front of BG, 1=Behind BG).

---

## Background Modes

### 1. Color Stack Mode
*Selected by READING from `$0021` during VBLANK.*
- Background color is determined by a circular 4-entry stack.
- Each card in BACKTAB can optionally "advance" the stack to the next color.

### 2. Colored Squares Mode
*A sub-mode of Color Stack.*
- Divides an 8x8 card into four 4x4 squares, each with its own color from the primary set.

### 3. Foreground/Background (FGBG) Mode
*Selected by WRITING to `$0021` during VBLANK.*
- Each card explicitly defines its own foreground and background colors.
- Restricted to GROM/GRAM cards #0-63.

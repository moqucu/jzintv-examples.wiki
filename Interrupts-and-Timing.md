# Interrupts and Timing

The Intellivision uses a single primary interrupt source: the **STIC** (Standard Television Interface Circuit). This interrupt occurs at the end of active display during the Vertical Blanking period.

---

## Overview
- **NTSC Rate:** ~60 Hz (59.92 Hz)
- **PAL Rate:** 50 Hz
- **Purpose:** 
  1. **Resource Access:** STIC registers and Graphics Memory (GROM/GRAM) are only accessible to the CPU during VBLANK while the display is enabled.
  2. **Display Enable:** The program must write to `$0020` during every VBLANK to keep the display active.
  3. **System Heartbeat:** Provides a fixed timebase for sound updates, timers, and game logic.

---

## Timing Parameters

| Parameter | NTSC | PAL (Estimated) |
|:---|:---|:---|
| STIC Clock Rate | 3.579545 MHz | 4.00 MHz |
| CP-1600 Clock Rate | 894.886 kHz | 1.00 MHz |
| CPU Cycles / Frame (Display Off) | 14934 | ~20000 |
| CPU Cycles / Frame (Display On) | ~13518 | ~18584 |
| CPU Cycles / Scanline | 57 | ~57 |
| **VBLANK Register Window** | **~2000 cycles** | (Higher) |
| **VBLANK GRAM Window** | **~3780 cycles** | (Higher) |

---

## The ISR Vector (`$0100`)
The Intellivision EXEC dispatches interrupts to the address stored at `$0100-$0101`. To "hook" the interrupt, you must update this vector atomically.

### Safe Vector Update (Double-Byte)
```asm
; Assume R0 has address of interrupt handler
MVO     R0,     $100
SWAP    R0
MVO     R0,     $101
```
*Note: MVO and SWAP are non-interruptible, ensuring the vector isn't updated partially.*

---

## Interrupt Dispatcher ($1004)
The EXEC performs the following on every interrupt:
1. Saves registers R0-R5 and status flags to the stack.
2. Calls the user ISR via the vector at `$0100`.
3. Restores registers and flags upon return.

---

## Programming Best Practices

### 1. Critical Sections
If the main program and ISR share data, wrap the main program's access in `DIS` (Disable Interrupts) and `EIS` (Enable Interrupts) to ensure atomicity.

### 2. BUSRQ and Non-Interruptible Code
The STIC must periodically halt the CPU (via `BUSRQ`) to fetch background cards. If the CPU executes too many non-interruptible instructions (shifts, `MVO`) in a row (more than ~40-50 cycles), the `BUSRQ` is ignored, causing the screen to "jump."
- **Tip:** Insert a `NOP` every 3-4 `MVO` instructions.

### 3. Stack Space
The EXEC's dispatcher uses about 9 words of stack space. Ensure your stack (starting at `$02F1` and growing upwards) has enough headroom.

### 4. Reentrancy
Functions called by both the main loop and the ISR must be **reentrant**. Avoid using fixed temporary variables; use registers or the stack instead.

---

## ISR Tricks

### Saving Stack Space
In a non-EXEC game, you don't need to return to the dispatcher via `R5`. You can jump directly to the return code at `$1014`:
```asm
ISR:    ; ... do stuff ...
        J       $1014   ; Return via EXEC return code
```

### Fast Initialization
To bypass the EXEC's slow startup, set up an "initialization ISR" that resets the stack pointer (`$2F0`), blasts GRAM with data, and then branches directly to your game's main loop.

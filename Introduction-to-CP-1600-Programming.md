# Introduction to CP-1600 Programming on the Intellivision
**By Joe Zbiciak**

## Foreword
Hello! Welcome to the wonderful world of the CP-1600 assembly language.

This document aims to be a gentle introduction to the CP-1600 processor and its assembly language. It's meant to help bridge the gap of understanding from high-level languages like BASIC to the environment that the CP-1600 offers.

(Note: The actual chip used in the Intellivision is the **CP-1610**. "CP-1600" is the generic name for the processor family.)

---

## Table of Contents
1. [General Computer Arithmetic Overview](#1-general-computer-arithmetic-overview)
2. [Architecture Overview](#2-architecture-overview)
3. [Jumps and Branches](#3-jumps-and-branches)
4. [Instruction Set Reference](#4-instruction-set-reference)
5. [Glossary of Terms](#glossary-of-terms)

---

## 1. General Computer Arithmetic Overview

### 1.1 Binary, Decimal and Hexadecimal
Numbers in the computer are stored as sequences of 0s and 1s, known as **binary**. Hexadecimal (base-16) is used as a shorthand, where each hex digit maps to exactly four binary digits.

| Hex | Binary | Decimal |
| :--- | :--- | :--- |
| 0 | 0000 | 0 |
| 9 | 1001 | 9 |
| A | 1010 | 10 |
| F | 1111 | 15 |

### 1.2 Two's Complement
The CP-1600 uses **Two's Complement** for signed numbers. This allows the CPU to use the same hardware for both signed and unsigned addition.
- **Sign Bit:** The leftmost bit (Bit 15). 0 = Positive, 1 = Negative.
- **Negation:** To negate a number, invert all bits (1s complement) and add 1.

### 1.3 Status Flags
The CP-1600 provides four primary status flags:
- **S (Sign):** Copy of the result's sign bit.
- **Z (Zero):** Set if the result is zero.
- **O (Overflow):** Set if a signed arithmetic overflow occurred.
- **C (Carry):** The 17th bit of the result.

---

## 2. Architecture Overview

### 2.1 System Overview
The CP-1600 is a Von Neumann architecture with a unified 16-bit address space (64K words). Peripherals, RAM, and ROM all share this space.

### 2.2 Registers
The CPU has 8 16-bit general-purpose registers:
- **R0:** General purpose.
- **R1 - R3:** Data counters (indirect addressing).
- **R4 - R5:** Auto-incrementing data counters.
- **R6:** Stack pointer (auto-increment on write, auto-decrement before read).
- **R7:** Program Counter.

### 2.3 Addressing Modes
- **Implied:** `CLRC`
- **Register:** `ADDR R1, R2`
- **Immediate:** `MVII #$0042, R3`
- **Direct:** `MVI $01F0, R3`
- **Indirect:** `MVI@ R4, R0` (Access memory via register).

### 2.4 Double Byte Data (SDBD)
Since many Intellivision ROMs are 10-bits wide, the `SDBD` instruction allows reading 16-bit quantities as two 8-bit bytes (Little Endian).

---

## 3. Jumps and Branches

### 3.1 Unconditional Jumps
- `J label`: Absolute jump.
- `B label`: Relative branch (limited range in 10-bit ROMs).

### 3.2 Subroutines (JSR)
`JSR R5, label` calls a subroutine and stores the return address in R5.
To return: `MOVR R5, R7`.

### 3.3 Conditional Branches
Paired with `CMPR` (Compare), these provide `IF..THEN` logic:
- `BEQ` / `BNEQ`: Equal / Not Equal.
- `BGT` / `BLT`: Signed Greater Than / Less Than.
- `BC` / `BNC`: Unsigned comparisons (Carry flag).

---

## 4. Instruction Set Reference (Common)

| Mnemonic | Operation |
| :--- | :--- |
| `MVII #x, Ry` | Ry = Constant |
| `MVI x, Ry` | Ry = PEEK(x) |
| `MVO Rx, y` | POKE y, Rx |
| `ADDR Rx, Ry` | Ry = Ry + Rx |
| `INCR Rx` | Rx = Rx + 1 |
| `PSHR Rx` | Push Rx to stack |
| `PULR Rx` | Pull Rx from stack |

---

## Glossary of Terms
- **Decle:** A 10-bit number (common in Inty ROMs).
- **LIFO:** Last-In, First-Out (Stack behavior).
- **STIC:** Standard Television Interface Chip (Graphics).
- **GRAM / GROM:** Graphics RAM and ROM.

# CP-1600 Instruction Summary

This table provides a quick reference for the CP-1600 instruction set, including cycle counts and common comments.

---

## Register to Register
*Add 1 cycle if the destination is R6 (SP) or R7 (PC).*

| Mnemonic | Operation | Cycles | Comments |
|:---|:---|:---|:---|
| `MOVR` | Move Register | 6/7 | |
| `TSTR` | Test Register | 6/7 | `MOVR` to itself |
| `JR` | Jump to Register | 7 | `MOVR` to PC |
| `ADDR` | Add Registers | 6/7 | |
| `SUBR` | Subtract Registers | 6/7 | |
| `CMPR` | Compare Registers | 6/7 | Results not stored |
| `ANDR` | Logical AND | 6/7 | |
| `XORR` | Exclusive OR | 6/7 | |
| `CLRR` | Clear Register | 6/7 | `XORR` with itself |

---

## Single Register Operations
| Mnemonic | Operation | Cycles | Comments |
|:---|:---|:---|:---|
| `INCR` | Increment Register | 6/7 | |
| `DECR` | Decrement Register | 6/7 | |
| `COMR` | Complement Register | 6/7 | One's Complement |
| `NEGR` | Negate Register | 6/7 | Two's Complement |
| `ADCR` | Add Carry Bit | 6/7 | |
| `GSWD` | Get Status Word | 6/7 | |
| `RSWD` | Return Status Word | 6/7 | |
| `NOP` | No Operation | 6/7 | |

---

## Shifts and Rotates
*Non-interruptible. Add 2 cycles for 2-position shifts.*

| Mnemonic | Operation | Cycles | Comments |
|:---|:---|:---|:---|
| `SWAP` | Swap Bytes | 6 | One or two position |
| `SLL` | Shift Logical Left | 6 | |
| `SLR` | Shift Logical Right | 6 | |
| `SAR` | Shift Arithmetic Right | 6 | |
| `RLC` | Rotate Left thru Carry| 6 | |
| `RRC` | Rotate Right thru Carry| 6 | |
| `SLLC` | SLL thru Carry | 6 | |
| `SARC` | SAR thru Carry | 6 | |

---

## Control Instructions
| Mnemonic | Operation | Cycles | Comments |
|:---|:---|:---|:---|
| `HLT` | Halt | 4 | |
| `SDBD` | Set Double Byte Data | 4 | Must precede 16-bit access |
| `EIS` | Enable Interrupts | 4 | |
| `DIS` | Disable Interrupts | 4 | |
| `TCI` | Terminate Interrupt | 4 | |
| `CLRC` | Clear Carry | 4 | |
| `SETC` | Set Carry | 4 | |

---

## Jumps and Branches
*Add 2 cycles to branches if the condition is true.*

| Mnemonic | Operation | Cycles | Comments |
|:---|:---|:---|:---|
| `J` | Jump (Absolute) | 12 | |
| `JSR` | Jump to Subroutine | 12 | Return addr in R4, R5, or R6 |
| `B` | Branch (Relative) | 9 | Always |
| `BC` / `BNC` | Branch on Carry | 7 | |
| `BEQ` / `BNEQ` | Branch on Zero | 7 | |
| `BPL` / `BMI` | Branch on Sign | 7 | |
| `BGT` / `BLT` | Signed comparison | 7 | |

---

## Memory Access (I/O & Arithmetic)
| Mnemonic | Direct | Immed. | Indir. | Stack | Comments |
|:---|:---:|:---:|:---:|:---:|:---|
| `MVI` (Move In) | 10 | 8 | 8 | 11 | |
| `MVO` (Move Out)| 11 | 9 | 9 | 9 | Non-interruptible |
| `ADD` | 10 | 8 | 8 | 11 | |
| `CMP` | 10 | 8 | 8 | 11 | Result not saved |
| `XOR` | 10 | 8 | 8 | 11 | |

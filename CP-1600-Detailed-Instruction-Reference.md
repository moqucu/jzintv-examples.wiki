# CP-1600 Detailed Instruction Reference

This document provides the full technical specification for the CP-1600 instruction set, including bit-level encodings, cycle counts, and status flag behavior.

---

## 1. Symbolic Notation

### Operands
| Symbol | Description |
| :--- | :--- |
| **SSS** | Source Register (R0-R7) |
| **DDD** | Destination Register (R0-R7) |
| **MMM** | Register Address Mode (000-111) |
| **RR** | Register (0-3) |
| **N** | Number of Shifts (0=1, 1=2) |
| **EEEE** | External Condition Code (0-15) |
| **DA** | Destination Address |
| **SA** | Source Address |
| **I - I** | Immediate Data Word |
| **P - P** | Address Displacement for Branch |

### Address Modes (MMM)
- `000`: Direct address in location following instruction.
- `001`: Indirect address for Register 1.
- `010`: Indirect address for Register 2.
- `011`: Indirect address for Register 3.
- `100`: Indirect address for Register 4, post-increment.
- `101`: Indirect address for Register 5, post-increment.
- `110`: Indirect address for Register 6 (SP); post-increment for MVO, pre-decrement for all others.
- `111`: Indirect address for Register 7 (PC), post-increment (Immediate Data).

---

## 2. Register to Register
*Cycles: 6 (7 if destination is R6 or R7).*

| Mnemonic | Instruction Binary | Description | Flags |
| :--- | :--- | :--- | :--- |
| **MOVR** | `0 010 SSS DDD` | Move SSS to DDD | S, Z |
| **TSTR** | `0 010 SSS SSS` | Test SSS (Move to itself) | S, Z |
| **JR** | `0 010 SSS 111` | Jump to address in SSS (Move to PC) | S, Z |
| **ADDR** | `0 011 SSS DDD` | Add SSS to DDD | S, Z, C, OV |
| **SUBR** | `0 100 SSS DDD` | Subtract SSS from DDD | S, Z, C, OV |
| **CMPR** | `0 101 SSS DDD` | Compare SSS with DDD | S, Z, C, OV |
| **ANDR** | `0 110 SSS DDD` | Logical AND SSS with DDD | S, Z |
| **XORR** | `0 111 SSS DDD` | Exclusive OR SSS with DDD | S, Z |
| **CLRR** | `0 111 DDD DDD` | Clear Register DDD | S, Z |

---

## 3. Single Register
*Cycles: 6 (7 if register is R6 or R7).*

| Mnemonic | Instruction Binary | Description | Flags |
| :--- | :--- | :--- | :--- |
| **INCR** | `0 000 000 001 DDD` | Increment DDD | S, Z |
| **DECR** | `0 000 000 010 DDD` | Decrement DDD | S, Z |
| **COMR** | `0 000 000 011 DDD` | 1's Complement of DDD | S, Z |
| **NEGR** | `0 000 000 100 DDD` | 2's Complement of DDD | S, Z, C, OV |
| **ADCR** | `0 000 000 101 DDD` | Add Carry bit to DDD | S, Z, C, OV |
| **GSWD** | `0 000 000 110 DDD` | Get Status Word into DDD | - |
| **RSWD** | `0 000 000 111 SSS` | Restore Status Word from SSS | S, Z, C, OV |
| **NOP** | `0 000 000 110 10X` | No Operation | - |
| **SIN** | `0 000 000 110 11X` | Software Interrupt (pulse PCIT) | - |

---

## 4. Register Shift (Registers 0-3 only)
*Non-interruptible. Cycles: 6 (8 if n=2).*

| Mnemonic | Instruction Binary | Description | Flags |
| :--- | :--- | :--- | :--- |
| **SWAP** | `0 001 001 001 NRR` | Swap bytes of RR | S, Z |
| **SLL** | `0 001 001 000 NRR` | Shift Logical Left | S, Z |
| **RLC** | `0 001 001 010 NRR` | Rotate Left through Carry | S, Z, C, OV |
| **SLLC** | `0 001 001 011 NRR` | Shift Logical Left thru Carry | S, Z, C |
| **SLR** | `0 001 001 100 NRR` | Shift Logical Right | S, Z |
| **SAR** | `0 001 001 101 NRR` | Shift Arithmetic Right | S, Z |
| **RRC** | `0 001 001 110 NRR` | Rotate Right through Carry | S, Z, C |
| **SARC** | `0 001 001 111 NRR` | Shift Arithmetic Right thru Carry | S, Z, C, OV |

---

## 5. Control & Jump

### Control (4 Cycles)
| Mnemonic | Instruction Binary | Description | Flags |
| :--- | :--- | :--- | :--- |
| **HLT** | `0 000 000 000` | Halt CPU | - |
| **SDBD** | `0 000 000 001` | Set Double Byte Data (for next instruction)| - |
| **EIS** | `0 000 000 010` | Enable Interrupts | - |
| **DIS** | `0 000 000 011` | Disable Interrupts | - |
| **TCI** | `0 000 000 101` | Terminate Current Interrupt | - |
| **CLRC** | `0 000 000 110` | Clear Carry | C |
| **SETC** | `0 000 000 111` | Set Carry | C |

### Jump (12 Cycles)
| Mnemonic | Opcode | Description |
| :--- | :--- | :--- |
| **J** | `0 000 000 100 11 ppp...` | Jump to absolute address |
| **JSR** | `0 000 000 100 BB ppp...` | Jump to Subroutine (Return in R4-R6) |

---

## 6. Branches
*Cycles: 7 (9 if branch is taken).*
*Formula: PC = PC + 2 + Displacement*

| Mnemonic | Description | Condition |
| :--- | :--- | :--- |
| **B** | Unconditional Branch | Always |
| **BC** | Branch on Carry | C = 1 |
| **BNC** | Branch on No Carry | C = 0 |
| **BEQ** | Branch on Zero (Equal) | Z = 1 |
| **BNEQ** | Branch on Not Zero | Z = 0 |
| **BPL** | Branch on Plus | S = 0 |
| **BMI** | Branch on Minus | S = 1 |
| **BLT** | Branch on Less Than | S ^ OV = 1 |
| **BGE** | Branch on Greater or Equal | S ^ OV = 0 |
| **BEXT** | Branch on External | External Pin = True |

---

## 7. Memory & Data Addressing

### Direct Addressed (10-11 Cycles)
| Mnemonic | Binary | Description |
| :--- | :--- | :--- |
| **MVO** | `1 001 000 SSS` | Move Out to address A |
| **MVI** | `1 010 000 DDD` | Move In from address A |
| **ADD** | `1 011 000 DDD` | Add memory A to DDD |

### Immediate Data (8-9 Cycles)
| Mnemonic | Binary | Description |
| :--- | :--- | :--- |
| **MVII** | `1 010 111 DDD` | Move Immediate to DDD |
| **ADDI** | `1 011 111 DDD` | Add Immediate to DDD |

### Indirect Addressed (8-11 Cycles)
| Mnemonic | Binary | Description |
| :--- | :--- | :--- |
| **MVO@** | `1 001 MMM SSS` | Move Out indirect |
| **MVI@** | `1 010 MMM DDD` | Move In indirect |
| **PSHR** | `1 001 110 SSS` | Push SSS to Stack (MVO@ R6) |
| **PULR** | `1 010 110 DDD` | Pull DDD from Stack (MVI@ R6) |

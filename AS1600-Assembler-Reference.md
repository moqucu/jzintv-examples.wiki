# AS1600 Assembler Reference

AS1600 is the primary assembler for the Intellivision Development Kit. It is based on the retargetable Frankenstein Assembler by Mark Zenier, with CP-1600 support and modern extensions added by Joe Zbiciak.

## Quick Start
To assemble `program.asm` into an Intellicart `.ROM` file:
```bash
as1600 -o program.rom -l program.lst program.asm
```

To generate a `BIN+CFG` pair instead:
```bash
as1600 -o program.bin -l program.lst program.asm
```

---

## Directives and Syntax

### CPU Aliases
- **`SP`**: Alias for Register 6 (Stack Pointer).
- **`PC`**: Alias for Register 7 (Program Counter).

### Pseudo-Ops
| Pseudo-Op | Actual Instruction | Description |
| :--- | :--- | :--- |
| `TSTR Rx` | `MOVR Rx, Rx` | Test register for neg/zero |
| `CLRR Rx` | `XORR Rx, Rx` | Clear register to 0 |
| `PSHR Rx` | `MVO@ Rx, SP` | Push register on stack |
| `PULR Rx` | `MVI@ SP, Rx` | Pull register from stack |
| `CALL addr` | `JSR R5, addr` | Call a subroutine |
| `RETURN` | `MVI@ SP, PC` | Return from subroutine |

### Data Directives
- **`DECLE` / `DCW`**: Emit a single word (10 or 16 bits depending on `ROMWIDTH`).
- **`BYTE`**: Emit a single 8-bit byte.
- **`WORD` / `BIDECLE`**: Emit a 16-bit word in Double Byte Data (DBD) format (low byte then high byte).

---

## Intellicart & Memory Management

### `ORG` Extensions
AS1600 supports extended `ORG` syntax for bankswitching and memory attributes:
```asm
ORG inty_addr [, icart_addr [, icart_attr]]
```
- **`inty_addr`**: Address in the Intellivision memory map.
- **`icart_addr`**: Actual load address in the physical Intellicart RAM.
- **`icart_attr`**: Permissions string (e.g., `"+RW"` for RAM, `"+R"` for ROM).

### `MEMATTR` Directive
Used to adjust attributes on a specific range:
```asm
MEMATTR addr_lo, addr_hi, "+RWB"  ; Readable, Writable, Bankswitched
```

---

## Advanced Features

### Macros
Macros are supported via the `MACRO` and `ENDM` keywords. The special string `%%` expands to a unique integer for each macro expansion, useful for local labels. (See the [Macro System Reference](Macro-System-Reference) for details).

### Repeat Blocks
```asm
REPEAT 8
    MVI@ R4, R0
    MVO@ R0, R5
ENDR
```

### Array Symbols
Symbols can store lists of values or strings:
```asm
foo QSET 10, 20, 30
DECLE foo[1] ; Outputs 20
```

### Config Variables (`CFGVAR`)
Used to embed metadata into `.CFG` or `.ROM` files:
```asm
CFGVAR "author" = "Your Name"
CFGVAR "jlp" = 1 ; Enable JLP accelerators
```

---
*Original documentation by Joe Zbiciak.*

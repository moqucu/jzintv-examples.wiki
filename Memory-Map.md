# Intellivision Memory Map

This document describes the global memory map of the Intellivision system, including STIC registers, RAM, ROM, and peripheral mappings.

## Global Memory Map

### Access Key
| Access Type | Restriction |
| :--- | :--- |
| (none) | Accessible anytime. |
| **VBLANK 1** | Accessible during first ~2000 cycles of VBLANK. |
| **VBLANK 1a** | Same as VBLANK 1, but CPU cannot see the value read. |
| **VBLANK 2** | Accessible during first ~3780 cycles of VBLANK. |
| **VBLANK 2a** | Same as VBLANK 2, but CPU cannot see the value read. |
| **Write-Only** | Readable, but returns no data. |
| **ECS bank #** | ECS bank-switched ROM visible on specified bank. |

---

### Memory Regions

| Addresses | Access | Description |
| :--- | :--- | :--- |
| `$0000 - $007F` | VBLANK 1 | **STIC Registers** (MOB positions, attributes, collision, color stack, etc.) |
| `$0040 - $005F` | Write-Only| Intellicart Bank Switch registers |
| `$0080 - $0081` | | Intellivoice (Speech command and FIFO) |
| `$00E0 - $00E3` | | UART (ECS only) |
| `$00F0 - $00FF` | | **PSG #2** (ECS only) |
| `$0100 - $01EF` | | **8-Bit Scratch RAM** (includes VBLANK vector at `$0100-$0101`) |
| `$01F0 - $01FF` | | **PSG #1** (Master Component) |
| `$0200 - $035F` | | **16-bit System RAM** (includes BACKTAB at `$0200-$02EF`) |
| `$1000 - $1FFF` | | **Intellivision EXEC** (Reset vector at `$1000`, Interrupt at `$1004`) |
| `$3000 - $37FF` | VBLANK 2 | **GROM** (Graphics ROM) |
| `$3800 - $3AFF` | VBLANK 2 | **GRAM** (Graphics RAM) |
| `$4000 - $403F` | VBLANK 1a | STIC alias (read/write sensitive) |
| `$5000 - $6FFF` | | Default cartridge memory map (First 8K) |
| `$7800 - $7FFF` | VBLANK 2a | GRAM write-sensitive alias |
| `$8000 - $BFFF` | | Cartridge space / Keyboard Component RAM |
| `$F800 - $FFFF` | VBLANK 2a | GRAM write-sensitive alias |

---

## STIC and GRAM Aliases

### STIC Aliases
STIC registers are aliased at `$4000-$403F`, `$8000-$803F`, and `$C000-$C03F`.
- Sensitive to reads/writes during **VBLANK 1**.
- Writing to an alias updates the register.
- Reading from an alias triggers mode changes, but the **CPU cannot see the data** (returns 0 or indeterminate).

### GRAM Aliases
GRAM is aliased at `$7800-$7FFF`, `$B800-$BFFF`, and `$F800-$FFFF`.
- Writes during **VBLANK 2** update GRAM.
- Reads do not return GRAM data, making it safe to map ROM over these areas (but not RAM).

---

## Cartridge Memory Availability

Many addresses are available for cartridges, with some hardware-specific caveats:

| Range | Availability Notes |
| :--- | :--- |
| `$0400 - $04FF` | OK on all except Intellivision II. |
| `$0700 - $0CFF` | OK if no Intellivoice is present. |
| `$2000 - $2FFF` | OK if no ECS is present. |
| `$5000 - $5014` | ROM OK. RAM OK only if boot ROM at `$7000` or `$4800`. |
| `$7800 - $7FFF` | ROM OK. **Do not map RAM** (GRAM alias). |
| `$B800 - $BFFF` | ROM OK. **Do not map RAM** (GRAM alias). |

## EXEC Boot Sequence
1. Minimal initialization (Stack Pointer = `$2F1`, set up ISR).
2. Check for ROM at `$7000`; if found, jump there.
3. Check for ROM at `$4800`; if found, jump there.
4. Otherwise, use EXEC header at `$5000-$5014` for standard program startup.

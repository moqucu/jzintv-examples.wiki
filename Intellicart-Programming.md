# Intellicart Programming

The **Intellicart** is a RAM-based cartridge providing 64K x 16-bit worth of read/write storage. It is highly flexible, supporting custom memory maps and bankswitching.

---

## Features
- **RAM:** 64K x 16-bit (64K-words).
- **Attributes:** Granularity of 2K-words for Read, Write, and Bank-switched attributes.
- **Fine-tuning:** 256-word granularity for map trimming and bank-switching.
- **Interface:** Serial connection for downloading images from a PC.

---

## Memory Model
The Intellicart maintains its own 64K-word address space separate from the Intellivision's address space. Ranges of Intellivision addresses are mapped to specific Intellicart addresses.

### Attributes
- **Readable:** Acts as ROM.
- **Writeable:** Acts as RAM.
- **Bankswitched:** Can be remapped dynamically to any Intellicart address.
- **Narrow (Emulator only):** Supports 8-bit RAM emulation by ignoring upper-byte writes.

---

## Bankswitching Logic
Bankswitching allows a 2K-word window in Intellivision space to point anywhere in the 64K Intellicart space with 256-word granularity.

### Mapping Registers
Registers at `$0040 - $005F` control the mapping for each 2K range:

| Address | Range Modified | Address | Range Modified |
|:---:|:---|:---:|:---|
| `$0040` | `$0000 - $07FF` | `$0050` | `$0800 - $0FFF` |
| `$0045` | `$5000 - $57FF` | `$0055` | `$5800 - $5FFF` |
| `$0046` | `$6000 - $67FF` | `$0056` | `$6800 - $6FFF` |

### Address Calculation
When a bank-switch register is written with an 8-bit value (`bank_select`):
1. The CPU address's upper bits are cleared (`intv_addr & 0x07FF`).
2. The `bank_select` is shifted left 8 bits.
3. The two values are added to produce the final Intellicart address.

**Example:** 
Writing `$38` to `$0046` maps the Intellivision range `$6000 - $67FF` to the Intellicart range `$3800 - $3FFF`.

---

## Assembler Support (`as1600`)
You can specify Intellicart attributes directly in your assembly source:

- **ORG Mode:** `ORG $D000, $D000, "+RW"` (Set Read/Write).
- **MEMATTR:** `MEMATTR $D000, $D7FF, "+RWB"` (Set Read/Write/Bankswitched).
- **Separate Load Address:** `ORG $5000, $1000` (Map Inty `$5000` to Icart `$1000`).

---

## Important Programming Notes
> [!WARNING]
> Bank-switch registers have an **undefined state** at startup.
> - **Never** place startup code in a bank-switched section.
> - **Do not** map `$4800`, `$5000`, or `$7000` as bank-switchable, as it will break the EXEC boot sequence.
> - Always initialize your bank selectors before accessing bank-switched memory.

# Intellicart Hardware Reference

This document describes the low-level hardware operation of the Intellicart, including its memory mapping logic, bankswitching algorithm, and serial download protocol.

---

## Memory Map Architecture
The Intellicart has 64K words (16-bit) of internal RAM (`0x0000 - 0xFFFF`). It maps this RAM into the Intellivision's address space using a set of enable tables.

### Address Translation
By default, Intellivision address `0xYYYY` maps to Intellicart address `0xYYYY`. However, **bankswitching** allows any 2K window in Intellivision space to point to any 2K-aligned segment in Intellicart space.

**Bankswitching Algorithm:**
```c
New_Address = (Old_Address & 0x07FF) + (Bank_Offset << 8);
```
Where `Bank_Offset` is an 8-bit value stored in the **Bankswitch Offset Table**.

### Bankswitch Offset Table
This table is write-only from the Intellivision at addresses `0x0040 - 0x005F`.

| Inty Range | Register | Inty Range | Register |
| :---: | :---: | :---: | :---: |
| `0x0000-0x07FF` | `0x0040` | `0x0800-0x0FFF` | `0x0050` |
| `0x5000-0x57FF` | `0x0045` | `0x5800-0x5FFF` | `0x0055` |
| ... | ... | ... | ... |

**Example:**
To map Intellivision range `0x6000-0x67FF` to Intellicart RAM `0x1000-0x17FF`:
1. Calculate Offset: `0x1000 >> 8 = 0x10`.
2. Write `0x10` to Register `0x0046`.

---

## Serial Download Protocol
The Intellicart receives data via RS-232 (8N1, no flow control). The download process initializes the RAM and the enable tables.

### Protocol Steps
1. **Auto-Baud:** Send `0xA8`.
2. **Segment Count:** Send number of ROM segments ($N$).
3. **Check:** Send one's complement of $N$ (`~N`).
4. **Segments:** For each segment:
    - Send Start Address High Byte.
    - Send Start Address Low Byte.
    - Send Segment Data.
    - Send CRC-16 (High then Low).
5. **Enable Tables:** Send the Enable Table data (see below).
6. **CRC:** Send CRC-16 for the tables.

### Enable Tables
The Intellicart uses three tables to control access permissions.

#### 1. Access Table (16 Bytes)
Controls Read/Write/Bankswitch permissions for each 2K region.
- **Index:** Bits `<15:12>` of the address.
- **High Nibble:** Upper 2K of the 4K block.
- **Low Nibble:** Lower 2K of the 4K block.

**Nibble Bits:**
- **Bit 0:** Read Enable (ROM/RAM).
- **Bit 1:** Write Enable (RAM).
- **Bit 2:** Unused.
- **Bit 3:** Bankswitch Enable.

#### 2. Fine Address Restriction Table (32 Bytes)
Restricts access to smaller portions within a 2K window (e.g., to avoid STIC registers).
- **Format:** 64 nibbles (packed).
- **Nibble:** `0xxx 0yyy`
    - `xxx`: Lower bound (inclusive, 1-7).
    - `yyy`: Upper bound (inclusive, 1-7).
    - If `0`, no restriction.

---

## CRC-16 Algorithm
The Intellicart uses the standard **CRC-16-CCITT** polynomial (`0x1021`) with an initial value of `0xFFFF`.

```c
unsigned short crc_calc(unsigned short crc, unsigned char data) {
    return (crc << 8) ^ crctable[(crc >> 8) ^ data];
}
```
*(See the original manual or source code for the full lookup table.)*

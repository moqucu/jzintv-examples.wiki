# Graphics Memory (GROM and GRAM)

The Intellivision uses two types of graphics memory to store the 8x8 pixel patterns (called "cards") used for background scenery and Movable Objects (MOBs).

---

## Accessing Graphics Memory
- **GROM (Graphics ROM):** Mapped at `$3000 - $37FF` (2KB). Contains 256 fixed 8x8 pictures.
- **GRAM (Graphics RAM):** Mapped at `$3800 - $3AFF` (512B). Contains 64 programmable 8x8 pictures.

> [!IMPORTANT]
> GROM and GRAM are only accessible to the CPU during the **VBLANK** period or when the display is blanked. During active display, the STIC chip has exclusive access.

---

## Memory Layout
Each 8x8 picture (card) occupies 8 bytes. Altogether, there are 320 cards available.

| Card Range | Memory Source | Address Formula |
|:---|:---|:---|
| 0 - 255 | GROM | `$3000 + (card_number * 8)` |
| 256 - 319 | GRAM | `$3800 + ((card_number - 256) * 8)` |

---

## Picture Encoding
Each card is stored as a sequence of 8 bytes.
- **Byte 0:** Top row of pixels.
- **Byte 7:** Bottom row of pixels.
- **Bit 7:** Leftmost pixel.
- **Bit 0:** Rightmost pixel.

### Example: Letter 'R'
| Binary Pattern | Hex (DECLE) | Visual |
|:---|:---|:---|
| `%11111100` | `$FC` | `######..` |
| `%01100110` | `$66` | `.##..##.` |
| `%01100110` | `$66` | `.##..##.` |
| `%01111100` | `$7C` | `.#####..` |
| `%01100110` | `$66` | `.##..##.` |
| `%01100110` | `$66` | `.##..##.` |
| `%01100110` | `$66` | `.##..##.` |
| `%11100111` | `$E7` | `###..###` |

---

## GROM Catalog (ASCII)
GROM cards #0 through #94 correspond to ASCII characters #32 through #126. You can find a card number by taking the `ASCII Code - 32`.

### GROM Card Mapping (Hex)
| | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **0x** | | ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | / |
| **1x** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; | < | = | > | ? |
| **2x** | @ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O |
| **3x** | P | Q | R | S | T | U | V | W | X | Y | Z | [ | \ | ] | ^ | _ |
| **4x** | ` | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o |
| **5x** | p | q | r | s | t | u | v | w | x | y | z | { | \| | } | ~ | |

---

## Hardware Restrictions

### Foreground/Background Mode
When the STIC is in FGBG mode, cards **#64 through #255** are unavailable to both background cards and MOBs.

### Double-Resolution MOBs (8x16)
MOBs can be configured to use 8x16 resolution by concatenating two consecutive cards.
- The card number must be **even**.
- The even card provides the top 8x8 half.
- The next (odd) card provides the bottom 8x8 half.
- The STIC ignores the least significant bit (LSB) of the card number in this mode.

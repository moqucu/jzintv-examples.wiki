# Intellivoice Hardware

The Intellivoice module provides speech synthesis for the Intellivision using the **General Instruments SP-0256** processor.

---

## Memory Interface
The Intellivoice is mapped into two locations:

### ALD Register (`$0080`)
- **Read:** Bit 15 returns **LRQ** (Load Request). 
    - `1` = Ready for new command.
- **Write:** Address Load (ALD). Triggers playback of a sound from the SP-0256 internal ROM.

### FIFO Register (`$0081`)
- **Read:** Bit 15 returns **FIFO Full**.
    - `0` = Space available.
- **Write:** 
    - **Bit 10 = 1:** Clear the FIFO.
    - **Bit 10 = 0:** Provide new 10-bit decle to the 64-decle FIFO.

---

## Technical Details
- **Speech Core:** Uses a 12-pole IIR filter / LPC-based generator.
- **Compression:** Phrases are constructed from small subroutines within the SP-0256 microsequencer.

For detailed instruction sets, see the **[[SP-0256 Instruction Set|SP0256-Instruction-Set]]**.

---
*Technical reference documented by Joe Zbiciak.*

# SP0256 Allophone Library

This document provides a comprehensive guide to the SP0256-AL2 Allophone Library, used for speech synthesis on the Intellivoice module.

---

## Introduction
The allophone speech synthesis technique provides the ability to synthesize an unlimited vocabulary at a very low bit rate. The SP0256-AL2 contains 59 speech sounds (allophones) and 5 pauses. Each sound was excised from a word and analyzed using linear predictive coding (LPC).

---

## Allophone Usage Guidelines

### Table 6: Allophone Address Table

| Hex | Octal | Allophone | Sample Word | Duration | Hex | Octal | Allophone | Sample Word | Duration |
|:---:|:---:|:---:|:---|:---:|:---:|:---:|:---:|:---|:---:|
| 00 | 000 | PA1 | PAUSE | 10ms | 20 | 040 | /AW/ | Out | 370ms |
| 01 | 001 | PA2 | PAUSE | 30ms | 21 | 041 | /DD2/| Do | 160ms |
| 02 | 002 | PA3 | PAUSE | 50ms | 22 | 042 | /GG3/| Wig | 140ms |
| 03 | 003 | PA4 | PAUSE | 100ms| 23 | 043 | /VV/ | Vest | 190ms |
| 04 | 004 | PA5 | PAUSE | 200ms| 24 | 044 | /GG1/| Got | 80ms |
| 05 | 005 | /OY/ | Boy | 420ms| 25 | 045 | /SH/ | Ship | 160ms |
| 06 | 006 | /AY/ | Sky | 260ms| 26 | 046 | /ZH/ | Azure | 190ms |
| 07 | 007 | /EH/ | End | 70ms | 27 | 047 | /RR2/| Brain | 120ms |
| 08 | 010 | /KK3/| Comb | 120ms| 28 | 050 | /FF/ | Food | 150ms |
| 09 | 011 | /PP/ | Pow | 210ms| 29 | 051 | /KK2/| Sky | 190ms |
| 0A | 012 | /JH/ | Dodge | 140ms| 2A | 052 | /KK1/| Can't | 160ms |
| 0B | 013 | /NN1/| Thin | 140ms| 2B | 053 | /ZZ/ | Zoo | 210ms |
| 0C | 014 | /IH/ | Sit | 70ms | 2C | 054 | /NG/ | Anchor | 220ms |
| 0D | 015 | /TT2/| To | 140ms| 2D | 055 | /LL/ | Lake | 110ms |
| 0E | 016 | /RR1/| Rural | 170ms| 2E | 056 | /WW/ | Wool | 180ms |
| 0F | 017 | /AX/ | Succeed | 70ms | 2F | 057 | /XR/ | Repair | 360ms |
| 10 | 020 | /MM/ | Milk | 180ms| 30 | 060 | /WH/ | Whig | 200ms |
| 11 | 021 | /TT1/| Part | 100ms| 31 | 061 | /YY1/| Yes | 130ms |
| 12 | 022 | /DH1/| They | 290ms| 32 | 062 | /CH/ | Church | 190ms |
| 13 | 023 | /IY/ | See | 250ms| 33 | 063 | /ER1/| Fir | 160ms |
| 14 | 024 | /EY/ | Beige | 280ms| 34 | 064 | /ER2/| Fir | 300ms |
| 15 | 025 | /DD1/| Could | 70ms | 35 | 065 | /OW/ | Beau | 240ms |
| 16 | 026 | /UW1/| To | 100ms| 36 | 066 | /DH2/| They | 240ms |
| 17 | 027 | /AO/ | Aught | 100ms| 37 | 067 | /SS/ | Vest | 90ms |
| 18 | 030 | /AA/ | Hot | 100ms| 38 | 070 | /NN2/| No | 190ms |
| 19 | 031 | /YY2/| Yes | 180ms| 39 | 071 | /HH2/| Hoe | 180ms |
| 1A | 032 | /AE/ | Hat | 120ms| 3A | 072 | /OR/ | Store | 330ms |
| 1B | 033 | /HH1/| He | 130ms| 3B | 073 | /AR/ | Alarm | 290ms |
| 1C | 034 | /BB1/| Business | 80ms | 3C | 074 | /YR/ | Clear | 350ms |
| 1D | 035 | /TH/ | Thin | 180ms| 3D | 075 | /GG2/| Guest | 40ms |
| 1E | 036 | /UH/ | Book | 100ms| 3E | 076 | /EL/ | Saddle | 190ms |
| 1F | 037 | /UW2/| Food | 260ms| 3F | 077 | /BB2/| Business | 50ms |

---

## Rules for Concatenation

### Consonants
Consonants are produced by creating an occlusion or constriction in the vocal tract.
- **Voiceless stops** (PP, TT, KK) should be preceded by 50-80ms of silence.
- **Voiced stops** (BB, DD, GG) should be preceded by 10-30ms of silence.

### Vowels
Vowels are categorized by the position of the tongue (Front, Central, Back) and length (Short, Long, R-Colored).

| Tongue | Front | Central | Back |
| :--- | :--- | :--- | :--- |
| **High** | YR, IY, IH | | UW, UH |
| **Mid** | EY, EH, XR | ER, AX | OW, OY |
| **Low** | AE | AW, AY, AR, AA | AO |

---

## Example Word Sequences

| Word | Allophones | Word | Allophones |
| :--- | :--- | :--- | :--- |
| **ZERO** | ZZ YR OW | **ONE** | WW SS AX NN1 |
| **TWO** | TT2 UW2 | **THREE** | TH RR1 IY |
| **FOUR** | FF OR | **FIVE** | FF AY VV |
| **SIX** | SS SS IH PA3 KK2 SS | **SEVEN** | SS SS EH VV IH NN1 |
| **EIGHT** | EY PA3 TT2 | **NINE** | NN1 AA AY NN1 |
| **TEN** | TT2 EH NN1 | **HELLO** | HH2 EH LL AX OW |

---
*Reference: General Instruments SP0256-AL2 Allophone Dictionary.*

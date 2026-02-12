# PSG Reference (AY-3-8914)

The **Programmable Sound Generator (PSG)** in the Intellivision is the **AY-3-8914**. It provides three channels of sound, a noise generator, and an envelope controller.

---

## Memory Map (Master Component)

The PSG registers map to the following addresses in the Intellivision memory map:

| Address | Description | Register (Octal) |
|:---|:---|:---|
| `$01F0` | Channel A Period (Low 8 bits) | R0 |
| `$01F1` | Channel B Period (Low 8 bits) | R2 |
| `$01F2` | Channel C Period (Low 8 bits) | R4 |
| `$01F3` | Envelope Period (Low 8 bits) | R13 |
| `$01F4` | Channel A Period (High 4 bits) | R1 |
| `$01F5` | Channel B Period (High 4 bits) | R3 |
| `$01F6` | Channel C Period (High 4 bits) | R5 |
| `$01F7` | Envelope Period (High 8 bits) | R14 |
| `$01F8` | Enable Noise/Tone (Mixer) | R7 |
| `$01F9` | Noise Period (5 bits) | R6 |
| `$01FA` | Envelope Shape/Type (4 bits) | R15 |
| `$01FB` | Channel A Volume (6 bits) | R10 |
| `$01FC` | Channel B Volume (6 bits) | R11 |
| `$01FD` | Channel C Volume (6 bits) | R12 |
| `$01FE` | Right Controller Input | R16 |
| `$01FF` | Left Controller Input | R17 |

---

## Frequency Calculations

The PSG clock is half the system master clock. 
- **NTSC Master Clock:** 3.579545 MHz
- **PAL Master Clock:** 4.00 MHz

### Tone Frequency
The square-wave frequency for a channel is calculated as:
$$F_{tone} = \frac{	ext{Master Clock}}{32 	imes P_{channel}}$$
*(Where $P_{channel}$ is the 12-bit period register value.)*

### Envelope Frequency
The envelope frequency (for one full 16-step cycle) is:
$$F_{envp} = \frac{	ext{Master Clock}}{512 	imes P_{envp}}$$
*(Where $P_{envp}$ is the 16-bit envelope period value.)*

---

## Volume Control (AY-3-8914 Specific)
The AY-3-8914 volume registers use bits 4 and 5 for envelope selection, which differs from other AY-series chips:

| Bit 5 | Bit 4 | Behavior |
|:---:|:---:|:---|
| 0 | 0 | Use fixed volume (Bits 0-3). |
| 0 | 1 | Use envelope volume (Right-shifted by 2). |
| 1 | 0 | Use envelope volume (Right-shifted by 1). |
| 1 | 1 | Use envelope volume directly. |

---

## Mixer Control (Register `$01F8` / R7)
Bits 0-5 control the mixing of Tone and Noise for each channel. **0 = Enable, 1 = Disable.**

| Bit | Function |
|:---:|:---|
| 0 | Tone Enable Channel A |
| 1 | Tone Enable Channel B |
| 2 | Tone Enable Channel C |
| 3 | Noise Enable Channel A |
| 4 | Noise Enable Channel B |
| 5 | Noise Enable Channel C |
| 6 | I/O Port B Direction (0=In, 1=Out) |
| 7 | I/O Port A Direction (0=In, 1=Out) |

---

## Envelope Shapes (Register `$01FA` / R15)
The lower 4 bits control the envelope pattern:
- **Bit 3:** Continue
- **Bit 2:** Attack
- **Bit 1:** Alternate
- **Bit 0:** Hold

### Common Shapes:
- `1000`: Sawtooth (Falling) `\|\|\|`
- `1010`: Triangle `\/\/\/`
- `1100`: Sawtooth (Rising) `/|/|`
- `1110`: Triangle (Inverse) `/\/`

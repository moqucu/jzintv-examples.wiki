# Macro System Reference

AS1600 includes a powerful macro preprocessor based on the IMASM tool. Macros allow for textual substitution, nested definitions, and unique label generation.

---

## Defining Macros
Use the `MACRO` and `ENDM` keywords. Arguments are referenced by wrapping their names in `%` symbols.

### Unparenthesized Syntax
Best for macros that behave like new instructions.
```asm
MACRO COPY@ s, t, d
      MVI@ %s%, %t%
      MVO@ %t%, %d%
ENDM

; Usage:
COPY@ R4, R0, R5
```

### Parenthesized Syntax
Best for macros used as arguments to other instructions.
```asm
MACRO disp_ptr(r, c)
      ($200 + (%r%)*20 + (%c%))
ENDM

; Usage:
MVII #disp_ptr(5, 7), R4
```

---

## Advanced Macro Features

### Local Labels (`%%`)
The `%%` string expands to a unique integer for every macro expansion in the program. This prevents label collisions.
```asm
MACRO FOO
    CMPR R0, R1
    BGT  nope.%%
    SUBR R0, R1
nope.%%:
ENDM
```

### Argument Pasting
You can concatenate arguments with other text:
```asm
MACRO fg_col(x)
     DECLE COLORS.fg_%x%
ENDM

fg_col(Green) ; Expands to DECLE COLORS.fg_Green
```

### Brbracketed Arguments
Brackets `[...]` allow arguments to contain commas or leading/trailing whitespace, which is useful for passing multiple arguments to a nested macro.

---

## Standalone Usage (IMASM)
The macro expander is also available as a standalone tool `imasm`:
```bash
imasm input.asm output.i
```
This is useful for preprocessing files that are not yet valid CP-1600 assembly.

---
*Original documentation by Joe Zbiciak and Joe Fisher.*

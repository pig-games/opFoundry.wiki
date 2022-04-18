The file format shares the exact same layout as the in-editor memory layout for an assembly file.


# Use of PETSCII vs Screen codes in file format (and memory representation)

I'm currently leaning towards using Screen codes for all text in both file format and memory representation. The reason for this is simple, to reduce the amount of back and forth translation during 'regular' use (loading/saving, editing and assembling of modules).
For translation from and to PETSCII and/or ASCII, import/export functionality can be created both in the native assembler itself and on 'modern' platforms. It is assumed this import/export use will be much less frequent and can be easily automated on the 'modern' PC side in order to for example sync code with github.

# Grammatical specification of file format

The definition below uses an 'Augmented Backus-Nauer Form' like notation to formally specify the file format. A few specific modifications
have been added to the 'official ABNF' in order to make specifying a Commodore 8-bit data format a bit easier. In general, character values are assumed to be ScreenCode (default) or Petscii (explicitly specified), this may change as does everything.

* Prefer inCase over use of '-' to separate words in production rule names
* Additional core rules:
  * BYTE
  * WORD
  * TEND: end of a text byte, defaults to $FF
* Additional operators
  * | combines bits into bitfield
* Terminal value prefixes, where unambiguous the first % is left out
  * %%: binary
  * %$: hex


```
module        = header status body
header        = name size startOfBody symbolData
name          = ALPHA *(ALPHA / '_' / '.') TEND
size          = WORD
startOfBody   = WORD
status        = addressResolvedLine
body          = *line

line          = lineType lineSize lineAddress 1*lineSegment

lineType      = LT_RELAD | LT_COMM | LT_MCUSE | LT_MCDEF | LT_DIR | LT_LBUSE | LT_INST | LT_LBDEF

LT_RELAD      = %1000_0000             ; Line address is relative if set, absolute if unset
LT_COMM       = %0100_0000             ; Line contains a comment
LT_MCUSE      = %0010_0000             ; Line uses a macro
LT_MCDEF      = %0001_0000             ; Line defines a macro
LT_DIR        = %0000_1000             ; Line uses a directive
LT_LBUSE      = %0000_0100             ; Line uses a label
LT_INST       = %0000_0010             ; Line contains instruction
LT_LBDEF      = %0000_0001             ; Line defines a label

lineSize      = BYTE
lineAddress   = WORD

lineSegment   =
```

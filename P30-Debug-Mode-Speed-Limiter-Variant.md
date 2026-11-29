**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6013` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | High |

Values: option byte used only when 6011 is non-zero; bit 7 becomes flag 216h.2, the variant that has the road speed limiter (0x7A3E, 0x1828); with 6011 = 0 the flag is the inverted bit 6 of the gearbox strap input, or 0 when 600B is non-zero.

## In the code

0x55D3 to 0x55EC: when r0 (byte 6011) is not zero, LCB A, tbl\_6013; SLLB A; MB 216h.2, C; otherwise RC, and with 600B = 0 the strap sample shifted twice and inverted

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

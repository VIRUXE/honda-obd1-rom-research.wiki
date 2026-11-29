**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6012` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | High |

Values: option byte used only when 6011 is non-zero; bit 7 becomes flag 216h.3 (automatic gearbox); with 6011 = 0 the flag is bit 7 of the gearbox strap input.

## In the code

0x55C5 to 0x55D0: LB A, r2 (the strap sample); when r0 (byte 6011) is not zero, LCB A, tbl\_6012; SLLB A; MB 216h.3, C

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

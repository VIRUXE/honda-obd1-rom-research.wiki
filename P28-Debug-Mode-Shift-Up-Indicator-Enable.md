**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6102` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium, carried from the P30 type |

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 227h.3; with 6011 = 0 the flag is 216h.0 if 600C is non-zero, else 0. Carried from the table at 0x6018 of the P30 type, whose code this was read from (the tables were paired by code 10, order); the RAM addresses named are that ROM's.

## In the code

564D -&gt; 565E MB 227h.3,C. 227h.3 is tested at 45C5 (clear = skip the whole P0.5 gear/speed routine that uses tbl\_69a8/tbl\_69be), 3EA8 (neutral-switch change holds gear detection, timer 2D2h), 4855 (neutral switch 211h.5 reported in status byte 39Dh) and 5FCB (skips the automatic's P0.5 code at 4468).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Debug Mode: Shift-Up Indicator Enable|P30-Debug-Mode-Shift-Up-Indicator-Enable]].

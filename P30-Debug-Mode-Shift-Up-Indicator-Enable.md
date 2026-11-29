**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6018` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 227h.3; with 6011 = 0 the flag is 216h.0 if 600C is non-zero, else 0.

## In the code

564D -&gt; 565E MB 227h.3,C. 227h.3 is tested at 45C5 (clear = skip the whole P0.5 gear/speed routine that uses tbl\_69a8/tbl\_69be), 3EA8 (neutral-switch change holds gear detection, timer 2D2h), 4855 (neutral switch 211h.5 reported in status byte 39Dh) and 5FCB (skips the automatic's P0.5 code at 4468).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

The same table in the other firmware type: [[P28 Debug Mode: Shift-Up Indicator Enable|P28-Debug-Mode-Shift-Up-Indicator-Enable]].

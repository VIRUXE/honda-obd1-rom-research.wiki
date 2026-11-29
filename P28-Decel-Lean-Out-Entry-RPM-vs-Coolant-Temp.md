**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x628F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Values: low-cam rpm code (A0h cold, 5Bh hot). Breakpoints: coolant temperature (0D9h).

## In the code

Same table as the P30 type's 6182 (same bytes; the align file paired 6182 with 645Bh, which is wrong). 460A-4623: MOV X1,#tbl\_629d (exit, already named) ; MOV X2,#tbl\_628f, kept when 216h.3 is clear (manual) ; CAL 5839 on 0D9h for X1 then X2 (461B, 4623); the pair is stored as the word 1A8h, entry in the high byte (P30 3F0B-3F20). The lean-out reading is carried from the P30 type. Placeholder input is right.

## In the emulator

With its values raised by a quarter: injector time +11 % at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Decel Lean-Out Entry RPM vs Coolant Temp|P30-Decel-Lean-Out-Entry-RPM-vs-Coolant-Temp]].

**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x643F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High |

Values: low-cam rpm code (A0h = 3000 rpm cold, 5Bh = 1422 rpm hot). Breakpoints: coolant temperature (0D9h).

## In the code

Same table as the P30 type's 631F (same bytes; the align file paired 631F with 645Bh, which is the automatic one). 45E7-4606: MOV X1,#tbl\_644d (resume, already named) ; MOV X2,#tbl\_643f, kept when 216h.3 is clear (manual) ; CAL 5839 on 0D9h for X1 (low byte) then X2 (high byte) of the stored threshold word (P30 3EED-3F08, word 17Ah used by the decel fuel cut compare). Placeholder input is right.

## In the emulator

With its values raised by a quarter: injector time -2 % at cold lift off (cold drive); fuel cut stop 3802 resume 2519 became - rpm at cold lift off (cold drive); number of injections 264 to 622 at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Decel Fuel Cut Entry RPM vs Coolant Temp|P30-Decel-Fuel-Cut-Entry-RPM-vs-Coolant-Temp]].

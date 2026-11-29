**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6283` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Read at 0x1862 by the linear rpm code 0C2h while flag 127h.1 is set. Values: fuel factor, byte / 128 (stock all 80h = 1.0), multiplied into the open-loop enrichment only while the knock retard 246h is 0Ch (3 degrees) or more (0x1840 to 0x186A). Breakpoints: engine speed (linear rpm code 0C2h, 35.21 rpm per step), 6 points.

## In the code

Same table as the P30 type's 6176 (hint confirmed). 185D-1862: with the high-cam flag 127h.1 set, LB A,0C2h ; MOV X1,#tbl\_6283 ; then the same CAL 5839 and multiply at 1865-1872 as 6277h. A 6-pair curve, not plain data.

## In the emulator

With its values raised by a quarter: injector time +14 % at lift off (knock failsafe set-up drive) and +3 % at full throttle (knock failsafe set-up drive). The code read this table only with knock control on, no knock board and the failsafe tables filled, with the P4.6 check bypassed and a knock retard above 7Fh, with the second retard curve, the P4.6 check bypassed and a knock retard above 7Fh.

The same table in the other firmware type: [[P30 Open Loop Enrichment Knock Multiplier vs RPM (High Cam)|P30-Open-Loop-Enrichment-Knock-Multiplier-vs-RPM-(High-Cam)]].

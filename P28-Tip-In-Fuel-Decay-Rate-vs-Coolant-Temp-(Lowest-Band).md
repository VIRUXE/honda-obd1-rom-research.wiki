**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6376` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | x (shown = stored / 256) |
| How sure | Medium |

Values: bytes 0-17: 6 triplets (coolant byte, word), word multiplier of the decay step (4Dh cold, 100h hot). Bytes 18-29 (6388h-6393h) are not part of it: they are the first two 6-byte entries (rpm code below 8Dh; gear 3 and up, then gear 1-2) of the Throttle Closing Fuel Reduction table named at 6394h. Breakpoints: coolant temperature (0D9h). Values shown as stored. A factor on word 2 of Acceleration Enrichment Decay Thresholds and Rate, the step per firing below word 1 (0x147F); 1.00 keeps it whole.

## In the code

Same table as the P30 type's 6269 (same bytes). 46BD-46C3: LB A,0D9h ; MOV X1,#tbl\_6376 ; VCAL 0 ; stored to 188h, loaded at 147F and multiplied with the entry of table 632Eh (P30 1E8h at 1395). Tail: 143C-1454 MOV X1,#tbl\_6394 ; +6 when gear 251h is below 3 ; SUB X1,#0Ch when rpm code 133h is below 8Dh ; VCAL 2, so that table really starts at 6388h and the item at 6394h holds only its last two entries.

## In the emulator

With its values raised by a quarter: injector time +248 % at cold lift off (cold drive); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Tip-In Fuel Decay Rate vs Coolant Temp (Lowest Band)|P30-Tip-In-Fuel-Decay-Rate-vs-Coolant-Temp-(Lowest-Band)]].

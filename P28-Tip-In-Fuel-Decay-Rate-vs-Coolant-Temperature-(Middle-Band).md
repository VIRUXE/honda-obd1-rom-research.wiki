**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6364` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | ms per firing (shown = stored x 75 / 256 x 0.0032) |
| How sure | Medium |

Values: 6 triplets (coolant byte, word): decay step factor, 004Dh cold to 0100h hot. Breakpoints: coolant temperature (0D9h). Values shown as stored. The acceleration enrichment falls by 4Bh x this / 256 injector counts per firing while it is between words 1 and 0 of Acceleration Enrichment Decay Thresholds and Rate (0x1499); shown as that step in milliseconds of injector time.

## In the code

Same table as the P30 type's 6257 (same bytes; the hints 6050 and 653A are wrong). 46B5-46BA: LB A,r2 (0D9h) ; MOV X1,#tbl\_6364 ; VCAL 0 (the triplet lookup of this ROM) ; stored to 186h, which 1499 loads into er0 for the decay of the throttle-opening enrichment 142h (P30 1E6h at 13A4). Placeholder input is right.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Tip-In Fuel Decay Rate vs Coolant Temperature (Middle Band)|P30-Tip-In-Fuel-Decay-Rate-vs-Coolant-Temperature-(Middle-Band)]].

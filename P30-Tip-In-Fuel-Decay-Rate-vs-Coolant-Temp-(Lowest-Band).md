**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6269` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | x (shown = stored / 256) |
| How sure | Medium |

Values: word multiplier of the decay step (4Dh cold, 100h hot). Breakpoints: coolant temperature (0C1h). Values shown as stored. A factor on word 2 of Acceleration Enrichment Decay Thresholds and Rate, the step per firing below word 1 (0x1395); 1.00 keeps it whole.

## In the code

403D..4042 and 5C05..5C06 VCAL 1, word stored in 1E8h; 1395..139C multiplies it by word [4] of the tbl\_6221 entry and subtracts the result from the transient fuel 13Ah when 13Ah is between the two tbl\_6221 thresholds. Below the lower one, tbl\_6257 (1E6h, same bytes) x 4Bh is used at 13A4. 3-byte entries.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Tip-In Fuel Decay Rate vs Coolant Temp (Lowest Band)|P28-Tip-In-Fuel-Decay-Rate-vs-Coolant-Temp-(Lowest-Band)]].

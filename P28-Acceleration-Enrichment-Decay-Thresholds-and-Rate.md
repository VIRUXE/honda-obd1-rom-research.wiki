**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x632E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 9 x 3 words |
| Units | per column: Fast decay above (ms): ms; Medium decay above (ms): ms; Final decay (ms per firing): ms |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 3 little-endian words, same entry selection as the acceleration enrichment table: word 0 = level above which the enrichment drops 100 per pass, word 1 = level above which it drops 75 x coolant factor 1E6h, word 2 = final decay rate, multiplied by coolant factor 1E8h. Units are those of the enrichment word 13Ah. Carried from the table at 0x6221 of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown in milliseconds of injector time (3.2 us per count): the enrichment level is added to the pulse as it stands. Above the first level it falls 100 counts (0.32 ms) per firing, between the two levels by the middle-band step, below the second by the final step times the lowest-band factor.

## In the code

1377-13B7: when no new tip-in, 13Ah is compared with word 0 (1387) and word 1 (1392) of the entry at 6221 + 172h and reduced by 100, by 75 x 1E6h (13A4) or by word 2 x 1E8h (1395-139C), never below the threshold just crossed; result back to 13Ah at 13CA.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Acceleration Enrichment Decay Thresholds and Rate|P30-Acceleration-Enrichment-Decay-Thresholds-and-Rate]].

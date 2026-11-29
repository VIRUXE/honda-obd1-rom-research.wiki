**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x610C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 2 bytes |
| Units | kPa per sample (shown = stored x 0.36105) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 2 words: word 0 for rising MAP, word 1 for falling MAP. Low byte = smallest MAP delta (0A8h, MAP code steps per sample) that is predicted at all, high byte = largest delta used. Stock 04h and 20h for both. Carried from the table at 0x6022 of the P30 type, whose code this was read from (the tables were paired by code 10, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

0962..0984: X1 = tbl\_6022 (+2 when 21Bh.4 is clear, MAP falling); LC A,[X1] ; CMPB A,r0 with r0 = 0A8h: at or below the low byte 0A7h is the unpredicted MAP (097C); LB A,ACCH then caps r0 at the high byte before the gain from tbl\_6026 is applied.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 MAP Prediction Delta Dead Band and Limit|P30-MAP-Prediction-Delta-Dead-Band-and-Limit]].

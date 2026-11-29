**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6022` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 2 x 2 bytes |
| Units | kPa per sample (shown = stored x 0.36105) |
| How sure | High |

Values: 2 words: word 0 for rising MAP, word 1 for falling MAP. Low byte = smallest MAP delta (0A8h, MAP code steps per sample) that is predicted at all, high byte = largest delta used. Stock 04h and 20h for both. Values shown as stored.

## In the code

0962..0984: X1 = tbl\_6022 (+2 when 21Bh.4 is clear, MAP falling); LC A,[X1] ; CMPB A,r0 with r0 = 0A8h: at or below the low byte 0A7h is the unpredicted MAP (097C); LB A,ACCH then caps r0 at the high byte before the gain from tbl\_6026 is applied.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 MAP Prediction Delta Dead Band and Limit|P28-MAP-Prediction-Delta-Dead-Band-and-Limit]].

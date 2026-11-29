**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x69C9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | kPa (shown = stored x 0.36105) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: counts subtracted from the manifold-vacuum (0A6h) threshold A8h (automatic) or B8h (manual). Breakpoints: barometric sample 0A4h (2 points, clamped). Carried from the table at 0x676B of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown in kPa: the manifold vacuum 0A6h is a difference of two readings on the MAP code's scale.

## In the code

5A11 loads 0A4h, VCAL 2 at 308F leaves the result in r6, 3090..309F subtract it from A8h/B8h and compare with 0A6h to pick the step (40h or 10h) with which 4F51 at 30BC moves the learned idle valve position 30Ch; the purpose of the vacuum test is inferred.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in the cold drive.

The same table in the other firmware type: [[P30 Idle Learning Vacuum Threshold Offset vs Barometer|P30-Idle-Learning-Vacuum-Threshold-Offset-vs-Barometer]].

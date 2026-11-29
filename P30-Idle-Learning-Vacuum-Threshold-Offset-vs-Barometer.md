**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x676B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | kPa (shown = stored x 0.36105) |
| How sure | Medium |

Values: counts subtracted from the manifold-vacuum (0A6h) threshold A8h (automatic) or B8h (manual). Breakpoints: barometric sample 0A4h (2 points, clamped). Values shown as stored. Shown in kPa: the manifold vacuum 0A6h is a difference of two readings on the MAP code's scale.

## In the code

5A11 loads 0A4h, VCAL 2 at 308F leaves the result in r6, 3090..309F subtract it from A8h/B8h and compare with 0A6h to pick the step (40h or 10h) with which 4F51 at 30BC moves the learned idle valve position 30Ch; the purpose of the vacuum test is inferred.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in the cold drive, with the automatic gearbox.

The same table in the other firmware type: [[P28 Idle Learning Vacuum Threshold Offset vs Barometer|P28-Idle-Learning-Vacuum-Threshold-Offset-vs-Barometer]].

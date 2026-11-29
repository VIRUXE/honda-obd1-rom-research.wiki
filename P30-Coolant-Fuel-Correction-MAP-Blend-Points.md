**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x602C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 2 x 4 bytes |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | High |

Values: 8 bytes of MAP codes: [0] high point automatic, [1] high point manual, [2] low point automatic, [3] low point manual for open loop; [4]..[7] the same for closed loop. Stock D0h high, 64h/51h low.

## In the code

1C77-1C89 pick the 4-byte half by the closed-loop flag 11Dh.0 and the column by 116h.3; CAL 4E4E at 1C94 clamps MAP 12Ch between the two points and interpolates between the two coolant-table factors 15Ah/15Bh (or 15Ch/15Dh, tables 6034/6042/6050 read at 3FE6-4001); result is the correction factor 153h (40h = 1.0) at 1C97.

## In the emulator

With its values raised by a quarter: injector time -1 % at cold pull (cold drive).

The same table in the other firmware type: [[P28 Coolant Fuel Correction MAP Blend Points|P28-Coolant-Fuel-Correction-MAP-Blend-Points]].

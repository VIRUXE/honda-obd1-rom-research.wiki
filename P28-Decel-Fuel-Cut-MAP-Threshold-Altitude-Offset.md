**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x648F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | kPa (shown = stored x 0.36105) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: MAP code subtracted from the cut threshold (0 at F9h, 30h at 00h). Breakpoints: barometric sample (0A4h), 2 points, clamped. Carried from the table at 0x636F of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

3EE5..3EEB VCAL 2 on 0A4h, stored in 17Ch; subtracted at 1773 and 1940 from the fuel-cut MAP threshold curves tbl\_6363/tbl\_6357 before the compare with MAP 12Ch. Layout: x high, y, x low, y.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Decel Fuel Cut MAP Threshold Altitude Offset|P30-Decel-Fuel-Cut-MAP-Threshold-Altitude-Offset]].

**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x636F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | kPa (shown = stored x 0.36105) |
| How sure | High |

Values: MAP code subtracted from the cut threshold (0 at F9h, 30h at 00h). Breakpoints: barometric sample (0A4h), 2 points, clamped.

## In the code

3EE5..3EEB VCAL 2 on 0A4h, stored in 17Ch; subtracted at 1773 and 1940 from the fuel-cut MAP threshold curves tbl\_6363/tbl\_6357 before the compare with MAP 12Ch. Layout: x high, y, x low, y.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Decel Fuel Cut MAP Threshold Altitude Offset|P28-Decel-Fuel-Cut-MAP-Threshold-Altitude-Offset]].

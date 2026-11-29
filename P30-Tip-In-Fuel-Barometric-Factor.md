**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6293` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | (shown = stored / 128) |
| How sure | Medium |

Values: factor byte (80h at E3h and above, 40h at BDh and below). Breakpoints: barometric sample (0A4h), 2 points, clamped.

## In the code

3FCA..3FD0 VCAL 2 on 0A4h, stored in 171h; 129A multiplies 170h by it, then by 16Fh (coolant curve 606C) and 14Ch (intake air curve 607A), giving 1E4h, the scale used by 50B1 for transient fuel (1EA2). Layout: x high, y, x low, y.

## In the emulator

With its values raised by a quarter: injector time +8 % at cold tip in (cold drive) and +5 % at cold cruise (cold drive) (and in 1 more leg).

The same table in the other firmware type: [[P28 Tip-In Fuel Barometric Factor|P28-Tip-In-Fuel-Barometric-Factor]].

**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x63A0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | (shown = stored / 128) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: factor byte (80h at E3h and above, 40h at BDh and below). Breakpoints: barometric sample (0A4h), 2 points, clamped. Carried from the table at 0x6293 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

3FCA..3FD0 VCAL 2 on 0A4h, stored in 171h; 129A multiplies 170h by it, then by 16Fh (coolant curve 606C) and 14Ch (intake air curve 607A), giving 1E4h, the scale used by 50B1 for transient fuel (1EA2). Layout: x high, y, x low, y.

## In the emulator

With its values raised by a quarter: injector time +248 % at cold lift off (cold drive) and +6 % at cold tip in (cold drive) (and in 2 more legs); fuel cut stop 3802 resume 2519 became stop 3897 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Tip-In Fuel Barometric Factor|P30-Tip-In-Fuel-Barometric-Factor]].

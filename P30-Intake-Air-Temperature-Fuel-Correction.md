**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x607A` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 32768) |
| How sure | Hand-named, read from the code |

Fuel multiplier by intake air temperature. 1.00 changes nothing; more is richer.

## In the emulator

With its values raised by a quarter: injector time +27 % at cold tip in (cold drive) and +25 % at cold cruise (cold drive) (and in 39 more legs).

The same table in the other firmware type: [[P28 Intake Air Temperature Fuel Correction|P28-Intake-Air-Temperature-Fuel-Correction]].

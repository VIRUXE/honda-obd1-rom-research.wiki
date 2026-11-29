**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6172` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 32768) |
| How sure | Hand-named, read from the code |

Fuel multiplier by intake air temperature. 1.00 changes nothing; more is richer.

## In the emulator

With its values raised by a quarter: injector time +26 % at cold tip in (cold drive) and +25 % at cold pull (cold drive) (and in 39 more legs).

The same table in the other firmware type: [[P30 Intake Air Temperature Fuel Correction|P30-Intake-Air-Temperature-Fuel-Correction]].

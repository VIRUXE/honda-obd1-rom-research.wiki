**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6156` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Multiplier by coolant temperature on the extra fuel given when the throttle opens (kept in 181h, used at 0x1377). 1.00 changes nothing. It is not part of the coolant fuel correction itself.

## In the emulator

With its values raised by a quarter: injector time +248 % at cold lift off (cold drive) and +6 % at cold tip in (cold drive) (and in 2 more legs); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Transient Fuel Coolant Multiplier|P30-Transient-Fuel-Coolant-Multiplier]].

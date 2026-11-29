**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x606C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Multiplier by coolant temperature on the extra fuel given when the throttle opens (read at 0x400B, used at 0x129F). 1.00 changes nothing. It is not part of the coolant fuel correction itself.

## In the emulator

With its values raised by a quarter: injector time +8 % at cold tip in (cold drive) and +5 % at cold cruise (cold drive) (and in 1 more leg); idle valve duty +4.4 points at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Transient Fuel Coolant Multiplier|P28-Transient-Fuel-Coolant-Multiplier]].

**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x605E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature at high manifold pressure in closed loop. 1.00 changes nothing; more is richer. CROME calls this one Auto Tranny, which the code does not bear out.

## In the emulator

With its values raised by a quarter: injector time +19 % at load and +18 % at tip in (and in 5 more legs).

The same table in the other firmware type: [[P28 Coolant Fuel Correction (Closed Loop, High Load)|P28-Coolant-Fuel-Correction-(Closed-Loop,-High-Load)]].

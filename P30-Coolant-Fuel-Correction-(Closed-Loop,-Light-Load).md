**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6050` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature at light load in closed loop. 1.00 changes nothing; more is richer. Flat in the factory ROM. CROME calls this one Closed Loop.

## In the emulator

With its values raised by a quarter: injector time +22 % at cruise 100 (automatic drive) and +22 % at cruise 60 (automatic drive) (and in 24 more legs).

The same table in the other firmware type: [[P28 Coolant Fuel Correction (Closed Loop, Light Load)|P28-Coolant-Fuel-Correction-(Closed-Loop,-Light-Load)]].

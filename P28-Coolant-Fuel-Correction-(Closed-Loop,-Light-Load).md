**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x613A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature at light load in closed loop (kept in 16Ch).

## In the emulator

With its values raised by a quarter: injector time +15 % at cruise 60 (automatic drive) and +2 % at stop in gear (automatic drive) (and in 1 more leg).

The same table in the other firmware type: [[P30 Coolant Fuel Correction (Closed Loop, Light Load)|P30-Coolant-Fuel-Correction-(Closed-Loop,-Light-Load)]].

**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6148` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature at high manifold pressure in closed loop (kept in 16Dh).

## In the emulator

With its values raised by a quarter: injector time +21 % at load and +20 % at tip in (and in 5 more legs).

The same table in the other firmware type: [[P30 Coolant Fuel Correction (Closed Loop, High Load)|P30-Coolant-Fuel-Correction-(Closed-Loop,-High-Load)]].

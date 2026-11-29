**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6034` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature. 1.00 changes nothing; more is richer. Which case each of these curves serves was read from the code that builds the coolant fuel factor (0x1C6F to 0x1C97 and 0x5BC5 to 0x5C02): it blends a light-load and a high-load curve by manifold pressure, with one pair for open loop and one for closed loop. CROME calls this one Open Loop.

## In the emulator

With its values raised by a quarter: injector time +22 % at cold idle (cold drive) and +22 % at after start (cold drive) (and in 8 more legs).

The same table in the other firmware type: [[P28 Coolant Fuel Correction (Open Loop, Light Load)|P28-Coolant-Fuel-Correction-(Open-Loop,-Light-Load)]].

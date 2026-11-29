**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x62FF` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 8 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | ms (shown = stored x 0.0032) |
| How sure | Hand-named, read from the code |

Injector time while the starter turns the engine, by coolant temperature.

## In the emulator

With its values raised by a quarter: injector time +23 % at cranking (cold drive) and +22 % at cranking (second warm drive) (and in 6 more legs).

The same table in the other firmware type: [[P28 Cranking Fuel vs Coolant Temperature|P28-Cranking-Fuel-vs-Coolant-Temperature]].

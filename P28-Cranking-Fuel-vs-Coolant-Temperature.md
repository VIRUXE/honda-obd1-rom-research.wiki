**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x641C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | ms (shown = stored x 0.0032) |
| How sure | Hand-named, read from the code |

Injector time while the starter turns the engine, by coolant temperature.

## In the emulator

With its values raised by a quarter: injector time +23 % at cranking (cold drive) and +22 % at cranking (automatic drive) (and in 6 more legs).

The same table in the other firmware type: [[P30 Cranking Fuel vs Coolant Temperature|P30-Cranking-Fuel-vs-Coolant-Temperature]].

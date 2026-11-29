**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x619F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 8 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 1024) |
| How sure | Hand-named, read from the code |

Extra fuel just after the engine starts, by coolant temperature. A bigger number is more fuel; the scale is CROME's (stored value / 1024).

## In the emulator

With its values raised by a quarter: injector time +18 % at after start (cold drive) and +14 % at cold tip in (cold drive) (and in 13 more legs).

The same table in the other firmware type: [[P30 After-Start Fuel vs Coolant Temperature|P30-After-Start-Fuel-vs-Coolant-Temperature]].

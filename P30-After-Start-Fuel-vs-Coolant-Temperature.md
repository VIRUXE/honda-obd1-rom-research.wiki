**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x60A7` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 1024) |
| How sure | Hand-named, read from the code |

Extra fuel just after the engine starts, by coolant temperature. A bigger number is more fuel; the scale is CROME's (stored value / 1024).

## In the emulator

With its values raised by a quarter: injector time +20 % at after start (cold drive) and +15 % at cold tip in (cold drive) (and in 13 more legs).

The same table in the other firmware type: [[P28 After-Start Fuel vs Coolant Temperature|P28-After-Start-Fuel-vs-Coolant-Temperature]].

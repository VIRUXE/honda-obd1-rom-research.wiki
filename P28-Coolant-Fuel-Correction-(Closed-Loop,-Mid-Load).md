**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x78CB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature at mid load in closed loop (0x788F to 0x7896, kept in 1FFh). 1.00 changes nothing. Among the instructions (0x78CB) in the ROM with number 304.

## In the emulator

With its values raised by a quarter: injector time +22 % at cruise 100 (automatic drive) and +18 % at cruise lean (and in 9 more legs); spark +0.5° at stall test (automatic drive).

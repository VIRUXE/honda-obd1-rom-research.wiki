**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x7923` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (shown = 7324.22 / stored) |
| How sure | Hand-named, read from the code |

The crank period high byte (0C5h; rpm = 1875000 / (value x 256), so 12h is about 400 rpm) at and below which Cranking Fuel Fast-Cranking Factor applies in full, by coolant temperature (two points, 0x7904 to 0x790A). Shown as stored. Among the instructions (0x7923) in the ROM with number 304. Shown as engine speed: the byte is the high byte of the crank period, rpm = 1875000 / (256 x byte).

## In the emulator

With its values raised by a quarter: injector time -3 % at cranking (automatic drive) and -3 % at cranking (second warm drive) (and in 2 more legs).

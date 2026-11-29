**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x791F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 128) |
| How sure | Hand-named, read from the code |

Multiplier on the cranking fuel when the engine cranks fast, by coolant temperature (two points, 0x790B to 0x7910). The multiplier runs from this value, with the crank period's high byte (0C5h) at or below Cranking Fuel Fast-Cranking Point vs Coolant, up to 1.00 at 30h (about 150 rpm) and slower (0x7911 to 0x791C, kept in 164h and applied to the cranking fuel at 0x14E8). Among the instructions (0x791F) in the ROM with number 304.

## In the emulator

With its values raised by a quarter: injector time +11 % at cranking (second warm drive) and +11 % at cranking (automatic drive) (and in 6 more legs).

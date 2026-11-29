**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x7DE3` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 128) |
| How sure | Hand-named, read from the code |

While the engine is cranking or stalled (flag 217h.5), the fuel factor 182h is the high-load open-loop coolant correction (16Bh) multiplied by this value / 128, and never less than 1.00 (0x1352, 0x7DD5 to 0x7DE0, 0x135F to 0x1370). Among the instructions (0x7DE3) in the ROM with number 304.

## In the emulator

With its values raised by a quarter: injector time +6 % at cold tip in (cold drive) and +4 % at cold cruise (cold drive) (and in 1 more leg).

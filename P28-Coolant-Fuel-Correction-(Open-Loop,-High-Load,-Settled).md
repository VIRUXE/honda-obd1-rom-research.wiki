**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6164` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

The level the high-load open-loop coolant correction fades to: the difference between that curve and this one is cut by a fortieth on each pass once the conditions at 0x1E94 to 0x1EB7 hold (kept in 16Fh; 0x1EB9 to 0x1ECC, 0x7863).

## In the emulator

With its values raised by a quarter: injector time +321 % at cold lift off (cold drive) and +23 % at cold pull (cold drive) (and in 2 more legs); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Coolant Fuel Correction (Open Loop, High Load, Settled)|P30-Coolant-Fuel-Correction-(Open-Loop,-High-Load,-Settled)]].

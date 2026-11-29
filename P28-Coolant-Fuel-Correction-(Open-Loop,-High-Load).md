**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x612C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature at high manifold pressure in open loop (kept in 16Bh). It also decides whether the Open Loop Enrichment Map is used: at 0x7BF1 the map's enrichment is dropped whenever it is smaller than this correction, so the engine gets the larger of the two, not both. After the start this value fades towards the Coolant Fuel Correction (Open Loop, High Load, Settled) curve (0x1EB9 to 0x1ECC).

## In the emulator

With its values raised by a quarter: injector time +248 % at cold lift off (cold drive) and -13 % at coast 2 (second warm drive) (and in 10 more legs); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Coolant Fuel Correction (Open Loop, High Load)|P30-Coolant-Fuel-Correction-(Open-Loop,-High-Load)]].

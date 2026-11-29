**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6042` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature at high manifold pressure in open loop. 1.00 changes nothing; more is richer. It also decides whether the Open Loop Enrichment Map is used: at 0x16FF the map's enrichment is dropped whenever it is smaller than this correction, so the engine gets the larger of the two, not both. That is why raising this curve can take fuel away at full throttle on a warm engine: once it passes the map's enrichment (1.18 in the factory ROM) the enrichment is dropped. CROME calls this one Max Bounds, with a question mark.

## In the emulator

With its values raised by a quarter: injector time -13 % at lift off and -13 % at coast 2 (second warm drive) (and in 8 more legs).

The same table in the other firmware type: [[P28 Coolant Fuel Correction (Open Loop, High Load)|P28-Coolant-Fuel-Correction-(Open-Loop,-High-Load)]].

**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6CBA` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition advance added while the engine is not hot, by coolant temperature, at light load; blended with the High Load curve by manifold pressure (0x45C7). CROME calls the matching P30 curve advance 2.

## In the emulator

With its values raised by a quarter: spark +3.3° at cool idle (cold drive) and +3.1° at cold idle (cold drive) (and in 28 more legs); dwell +2 % at after start (cold drive) and +2 % at cold idle (cold drive).

The same table in the other firmware type: [[P30 Cold Engine Ignition Advance (Light Load)|P30-Cold-Engine-Ignition-Advance-(Light-Load)]].

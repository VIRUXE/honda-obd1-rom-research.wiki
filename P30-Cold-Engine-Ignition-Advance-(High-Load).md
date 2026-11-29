**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A45` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition advance added while the engine is not hot, by coolant temperature, at high load; blended with the Light Load curve by manifold pressure. CROME calls this one advance 1.

## In the emulator

With its values raised by a quarter: spark +4.4° at cold tip in (cold drive) and +1.6° at cold pull (cold drive) (and in 4 more legs).

The same table in the other firmware type: [[P28 Cold Engine Ignition Advance (High Load)|P28-Cold-Engine-Ignition-Advance-(High-Load)]].

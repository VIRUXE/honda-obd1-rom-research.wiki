**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6CC8` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition advance added while the engine is not hot (coolant byte 23h or more), by coolant temperature, at high load; blended with the Light Load curve by manifold pressure between the cold pair of Ignition Temperature Correction MAP Blend Points (0x45C4, 0x0C16 to 0x0C2F, kept in 242h). It is added only while flag 221h.3 is set. CROME calls the matching P30 curve advance 1.

## In the emulator

With its values raised by a quarter: spark +4.4° at cold tip in (cold drive) and +1.6° at cold pull (cold drive) (and in 4 more legs).

The same table in the other firmware type: [[P30 Cold Engine Ignition Advance (High Load)|P30-Cold-Engine-Ignition-Advance-(High-Load)]].

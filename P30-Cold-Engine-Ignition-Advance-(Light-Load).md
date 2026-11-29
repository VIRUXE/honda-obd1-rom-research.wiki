**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A37` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition advance added while the engine is not hot (coolant under about 86 °C), by coolant temperature, at light load. Between the two manifold pressures of Ignition Temperature Correction MAP Blend Points the code blends this curve with the High Load one (0x3DEC, 0x0BD0). It is added only while flag 221h.3 is set. CROME calls this one advance 2.

## In the emulator

With its values raised by a quarter: spark +3.3° at cool idle (cold drive) and +3.1° at cold idle (cold drive) (and in 28 more legs); dwell +2 % at cold idle (cold drive) and +1 % at after start (cold drive); idle valve duty +4.5 points at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Cold Engine Ignition Advance (Light Load)|P28-Cold-Engine-Ignition-Advance-(Light-Load)]].

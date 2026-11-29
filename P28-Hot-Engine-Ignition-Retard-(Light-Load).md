**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6CDA` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out while the engine is hot (coolant byte under 23h), by coolant temperature, at light load; blended with the High Load curve by manifold pressure (0x45BD, kept in 254h). CROME calls the matching P30 curve retard 2.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Hot Engine Ignition Retard (Light Load)|P30-Hot-Engine-Ignition-Retard-(Light-Load)]].

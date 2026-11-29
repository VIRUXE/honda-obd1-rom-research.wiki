**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A57` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out while the engine is hot (coolant over about 86 °C), by coolant temperature, at light load; blended with the High Load curve by manifold pressure. All zero in the factory ROM. Read from the code only (0x3DEE, 0x0BE4): the emulator's drives never got the engine that hot. CROME calls this one retard 2.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Hot Engine Ignition Retard (Light Load)|P28-Hot-Engine-Ignition-Retard-(Light-Load)]].

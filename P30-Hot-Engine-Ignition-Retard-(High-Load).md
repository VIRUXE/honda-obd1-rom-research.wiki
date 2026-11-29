**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A63` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out while the engine is hot (coolant over about 86 °C), by coolant temperature, at high load. Read from the code only: the emulator's drives never got the engine that hot. CROME calls this one retard 1.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Hot Engine Ignition Retard (High Load)|P28-Hot-Engine-Ignition-Retard-(High-Load)]].

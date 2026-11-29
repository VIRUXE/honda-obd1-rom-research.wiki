**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6CE6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out while the engine is hot (coolant byte under 23h, about 86 °C), by coolant temperature, at high load; blended with the Light Load curve by manifold pressure between the hot pair of Ignition Temperature Correction MAP Blend Points, then negated (0x45BA to 0x45D9, 0x0C16 to 0x0C2F, kept in 242h). All zero in the factory ROM. CROME calls the matching P30 curve retard 1.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Hot Engine Ignition Retard (High Load)|P30-Hot-Engine-Ignition-Retard-(High-Load)]].

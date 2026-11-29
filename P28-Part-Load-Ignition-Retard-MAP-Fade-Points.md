**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6CB8` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 2 bytes |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | Hand-named, read from the code |

The Part Load Ignition Retard is whole at the lower manifold pressure and below, and gone at the upper one and above (0x0C5C, blend at 0x5821). Unlike the P30 type, the two bytes are next to each other.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Part Load Ignition Retard MAP Fade Points|P30-Part-Load-Ignition-Retard-MAP-Fade-Points]].

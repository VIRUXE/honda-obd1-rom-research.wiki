**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A34` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 3 bytes |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | Hand-named, read from the code |

The Part Load Ignition Retard is whole at the lower manifold pressure and below, and gone at the upper one and above. The byte between the two is not used.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Part Load Ignition Retard MAP Fade Points|P28-Part-Load-Ignition-Retard-MAP-Fade-Points]].

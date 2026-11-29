**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A99` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x701E) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

The lowest ignition angle the engine computer will give after all corrections, for each row of the high-cam maps (read at 0x0EB2, interpolated by row at 0x5079, kept in 249h). -6.00 is the bottom of the scale, so it limits nothing.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Minimum Ignition Advance (High Cam)|P28-Minimum-Ignition-Advance-(High-Cam)]].

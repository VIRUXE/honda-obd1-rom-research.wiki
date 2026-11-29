**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6AAD` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x701E) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

Used in place of Minimum Ignition Advance (High Cam) while flag 21Dh.4 is set (0x58C1), which the names of the neighbouring tables tie to torque reduction. The same numbers in the factory ROM.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Minimum Ignition Advance (High Cam, Torque Reduction)|P28-Minimum-Ignition-Advance-(High-Cam,-Torque-Reduction)]].

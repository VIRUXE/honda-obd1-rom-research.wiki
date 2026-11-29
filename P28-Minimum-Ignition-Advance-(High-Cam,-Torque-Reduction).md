**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6D30` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7028) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

Used in place of Minimum Ignition Advance (High Cam) while flag 21Dh.4 is set (0x0F79 adds 14h to the table address). The same numbers in the factory ROM.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Minimum Ignition Advance (High Cam, Torque Reduction)|P30-Minimum-Ignition-Advance-(High-Cam,-Torque-Reduction)]].

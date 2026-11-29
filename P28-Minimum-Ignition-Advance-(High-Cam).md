**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6D1C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7028) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

The lowest ignition angle the engine computer will give after all corrections, for each row of the high-cam maps (read at 0x0F66 with row index 1C7h and fraction 1C4h, interpolated at 0x5A46, kept in 24Ch). -6.00 is the bottom of the scale, so it limits nothing.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Minimum Ignition Advance (High Cam)|P30-Minimum-Ignition-Advance-(High-Cam)]].

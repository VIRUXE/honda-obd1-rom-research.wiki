**obd1-p30.xdf**, category [[P30 Ignition|P30-Ignition]]. Address `0x7316` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x701E; columns: MAP kPa at 0x7000) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Main map of the maps file |

When the spark fires at each engine speed (rows) and engine load (columns) while VTEC is on, in degrees before the piston reaches the top. A bigger number means an earlier spark.

## In the emulator

With its values raised by a quarter: spark +5.0° at full throttle (second warm drive) and +4.5° at full throttle (and in 2 more legs).

The same table in the other firmware type: [[P28 Ignition Map (High Cam)|P28-Ignition-Map-(High-Cam)]].

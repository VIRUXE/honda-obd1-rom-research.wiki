**obd1-p30.xdf**, category [[P30 Ignition|P30-Ignition]]. Address `0x724E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Main map of the maps file |

When the spark fires at each engine speed (rows) and engine load (columns) while VTEC is off, in degrees before the piston reaches the top. A bigger number means an earlier spark.

## In the emulator

With its values raised by a quarter: spark +11.1° at cruise 100 (automatic drive) and +9.9° at cruise rich (and in 38 more legs); dwell +2 % at cold tip in (cold drive) and +2 % at cold idle (cold drive) (and in 1 more leg); idle valve duty +4.5 points at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Ignition Map (Low Cam)|P28-Ignition-Map-(Low-Cam)]].

**obd1-p28.xdf**, category [[P28 Ignition|P28-Ignition]]. Address `0x72E4` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x7014; columns: MAP kPa at 0x7000) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Main map of the maps file |

When the spark fires at each engine speed (rows) and engine load (columns) while VTEC is off, in degrees before the piston reaches the top. A bigger number means an earlier spark.

The same table in the other firmware type: [[P30 Ignition Map (Low Cam)|P30-Ignition-Map-(Low-Cam)]].

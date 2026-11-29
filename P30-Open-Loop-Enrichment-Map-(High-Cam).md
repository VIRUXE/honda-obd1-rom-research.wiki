**obd1-p30.xdf**, category [[P30 Fuel|P30-Fuel]]. Address `0x7514` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x701E; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x 0.0078125) |
| How sure | Hand-named, read from the code |

The high-cam partner of the Open Loop Enrichment Map (Low Cam), read at 0x1686 while VTEC is on. 1.00 changes nothing.

## In the emulator

With its values raised by a quarter: injector time +14 % at coast 2 (second warm drive) and +14 % at lift off (and in 2 more legs).

The same table in the other firmware type: [[P28 Open Loop Enrichment Map (High Cam)|P28-Open-Loop-Enrichment-Map-(High-Cam)]].

**obd1-p28.xdf**, category [[P28 Fuel|P28-Fuel]]. Address `0x7618` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x7028; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x 0.0078125) |
| How sure | Hand-named, read from the code |

The high-cam partner of the Open Loop Enrichment Map (Low Cam), read at 0x17A3 while VTEC is on. 1.00 changes nothing.

## In the emulator

With its values raised by a quarter: injector time +14 % at lift off and +14 % at coast 2 (second warm drive) (and in 2 more legs).

The same table in the other firmware type: [[P30 Open Loop Enrichment Map (High Cam)|P30-Open-Loop-Enrichment-Map-(High-Cam)]].

**obd1-p28.xdf**, category [[P28 Fuel|P28-Fuel]]. Address `0x7122` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x7028; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x column multiplier x 0.25) |
| How sure | Main map of the maps file |

How much fuel the engine gets at each engine speed (rows) and engine load (columns) while VTEC is on. A bigger number means more fuel.

## In the emulator

With its values raised by a quarter: injector time +11 % at coast 2 (second warm drive) and +11 % at lift off (and in 2 more legs).

The same table in the other firmware type: [[P30 Fuel Map (High Cam)|P30-Fuel-Map-(High-Cam)]].

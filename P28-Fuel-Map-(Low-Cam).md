**obd1-p28.xdf**, category [[P28 Fuel|P28-Fuel]]. Address `0x7050` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x7014; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x column multiplier x 0.25) |
| How sure | Main map of the maps file |

How much fuel the engine gets at each engine speed (rows) and engine load (columns) while VTEC is off. A bigger number means more fuel.

## In the emulator

With its values raised by a quarter: injector time +23 % at stall test (automatic drive) and +23 % at kick down (automatic drive) (and in 37 more legs); spark +0.5° at stall test (automatic drive).

The same table in the other firmware type: [[P30 Fuel Map (Low Cam)|P30-Fuel-Map-(Low-Cam)]].

**obd1-p30.xdf**, category [[P30 Fuel|P30-Fuel]]. Address `0x7032` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x column multiplier x 0.25) |
| How sure | Main map of the maps file |

How much fuel the engine gets at each engine speed (rows) and engine load (columns) while VTEC is off. A bigger number means more fuel.

## In the emulator

With its values raised by a quarter: injector time +23 % at stall test (automatic drive) and +23 % at tip in (and in 37 more legs).

The same table in the other firmware type: [[P28 Fuel Map (Low Cam)|P28-Fuel-Map-(Low-Cam)]].

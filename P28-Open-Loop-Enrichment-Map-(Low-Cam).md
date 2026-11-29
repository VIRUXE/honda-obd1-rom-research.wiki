**obd1-p28.xdf**, category [[P28 Fuel|P28-Fuel]]. Address `0x7550` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x7014; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x 0.0078125) |
| How sure | Hand-named, read from the code |

Fuel multiplier for full load, with the rows and columns of the low-cam fuel map (read at 0x17B7, used from 0x17BD to 0x1892). When the engine computer enriches under load it takes the place of the coolant fuel correction: the fuel is multiplied by one or the other, never both. 1.00 changes nothing. Before it is used it is multiplied by the Open Loop Enrichment Coolant Multiplier and limited to 1.34, and it is dropped when the Coolant Fuel Correction (Open Loop, High Load) is the larger of the two (0x7BF1). Above 6000 rpm a countdown of 52 ticks starts, and once it has run out, or at once while the coolant is under 75 °C, the multiplier is 1.34 whatever the map says (0x187A to 0x1888).

## In the emulator

With its values raised by a quarter: injector time +14 % at steady load (second warm drive) and +14 % at kick down (automatic drive) (and in 4 more legs).

The same table in the other firmware type: [[P30 Open Loop Enrichment Map (Low Cam)|P30-Open-Loop-Enrichment-Map-(Low-Cam)]].

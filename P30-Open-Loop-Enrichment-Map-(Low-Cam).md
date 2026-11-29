**obd1-p30.xdf**, category [[P30 Fuel|P30-Fuel]]. Address `0x744C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x 0.0078125) |
| How sure | Hand-named, read from the code |

Fuel multiplier for full load, with the rows and columns of the low-cam fuel map (read at 0x169A, used from 0x16A0 to 0x1758 and at 0x1CFC). When the engine computer enriches under load it takes the place of the coolant fuel correction: the fuel is multiplied by one or the other, never both. 1.00 changes nothing; the factory ROM holds 1.18 over most of the loaded columns and 1.28 at the lowest speeds. Before it is used it is multiplied by the Open Loop Enrichment Coolant Multiplier and limited to 1.34, and it is dropped when the Coolant Fuel Correction (Open Loop, High Load) is the larger of the two. From the code, not seen in the emulator: above 6000 rpm a countdown of 52 ticks starts, and once it has run out, or at once while the coolant is under 75 °C, the multiplier is 1.34 whatever the map says. The wiki calls the map the closed-loop target; other tuning programs call it VE.

## In the emulator

With its values raised by a quarter: injector time +14 % at steady load (second warm drive) and +14 % at kick down (automatic drive) (and in 4 more legs).

The same table in the other firmware type: [[P28 Open Loop Enrichment Map (Low Cam)|P28-Open-Loop-Enrichment-Map-(Low-Cam)]].

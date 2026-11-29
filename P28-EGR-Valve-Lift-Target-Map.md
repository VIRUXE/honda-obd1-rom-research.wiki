**obd1-p28.xdf**, category [[P28 Outputs|P28-Outputs]]. Address `0x76E0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x703C; columns: MAP kPa at 0x700A) |
| Units | (shown = cell x 1) |
| How sure | Hand-named, read from the code |

How far the EGR valve is asked to open at each engine speed and load, with axes of its own. All zero in the factory ROM, which has EGR switched off. Shown as stored.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 EGR Valve Lift Target Map|P30-EGR-Valve-Lift-Target-Map]].

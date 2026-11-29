**obd1-p30.xdf**, category [[P30 Outputs|P30-Outputs]]. Address `0x75DC` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 11 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x 1) |
| How sure | Hand-named, read from the code |

Eleven rows read at 0x215E, next to the EGR test-mode curve; all zero in the factory ROM. Named from the P28 type, where the map in the same place is stored as the EGR valve command. The rows and columns shown are those of the main maps, which was not checked for this map. Shown as stored.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

The same table in the other firmware type: [[P28 EGR Valve Lift Target Map|P28-EGR-Valve-Lift-Target-Map]].

**obd1-p30.xdf**, category [[P30 Outputs|P30-Outputs]]. Address `0x75DC` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 11 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) |
| Units | V above closed (shown = cell x 0.01953125) |
| How sure | Hand-named, read from the code |

The EGR valve lift wanted, read at 0x215E and stored as the command 2F3h, which the code compares with the lift sensor's reading above its closed position (top eight bits of 5 V): in the emulator, 40h in the map gave 2F3h = 40h. All zero in the factory ROM. The rows and columns shown are those of the main maps, which was not checked for this map.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and EGR set-up drives. The code read this table only with EGR switched on and its thresholds in the code opened.

The same table in the other firmware type: [[P28 EGR Valve Lift Target Map|P28-EGR-Valve-Lift-Target-Map]].

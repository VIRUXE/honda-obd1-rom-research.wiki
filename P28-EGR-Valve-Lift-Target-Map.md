**obd1-p28.xdf**, category [[P28 Outputs|P28-Outputs]]. Address `0x76E0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 20 rows x 10 columns (rows: RPM at 0x703C; columns: MAP kPa at 0x700A) |
| Units | V above closed (shown = cell x 0.01953125) |
| How sure | Hand-named, read from the code |

How far the EGR valve is asked to open at each engine speed and load, with axes of its own: stored as the command 29Fh (0x24C4), which the code compares with the lift sensor's reading above its closed position (top eight bits of 5 V, 0x2E60 to 0x2E6E), after a factor [392h] / 128 (1.0 in the emulator). All zero in the factory ROM, which has EGR switched off.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and EGR set-up drives. The code read this table only with EGR switched on and its thresholds in the code opened (an automatic).

The same table in the other firmware type: [[P30 EGR Valve Lift Target Map|P30-EGR-Valve-Lift-Target-Map]].

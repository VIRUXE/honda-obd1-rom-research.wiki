**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6DF0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7028) |
| Units | ° (shown = cell x 0.25) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out for each row of the high-cam maps when knock control falls back on a fixed retard (0x0D22 to 0x0D38, kept in 246h): only with knock control switched on (flag 227h.6) and the knock input faulty (0EAh low nibble 0Fh, or 214h.7 set).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Knock Control Failsafe Retard (High Cam)|P30-Knock-Control-Failsafe-Retard-(High-Cam)]].

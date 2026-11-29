**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6B34` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x701E) |
| Units | ° (shown = cell x 0.25) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out for each row of the high-cam maps when knock control falls back on a fixed retard (read at 0x0CF5, kept in 243h and subtracted from the ignition at 0x0F0A).

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and knock failsafe set-up drives. The code read this table only with torque reduction and the knock failsafe, with the knock sensor on and no knock board, with the knock sensor on, no knock board and VTEC off, with the knock sensor on, no knock board and the low-cam failsafe table raised.

The same table in the other firmware type: [[P28 Knock Control Failsafe Retard (High Cam)|P28-Knock-Control-Failsafe-Retard-(High-Cam)]].

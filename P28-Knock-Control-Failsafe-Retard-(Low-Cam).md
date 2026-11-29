**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6E04` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7014) |
| Units | ° (shown = cell x 0.25) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out for each row of the low-cam maps when knock control falls back on a fixed retard (0x0D32), under the same conditions as the high-cam table: in the emulator only above about 7300 rpm, so only with VTEC off. All zero in the factory ROM. Its last 6 bytes lie past the label the listing puts at 0x6E12.

## In the emulator

With its values raised by a quarter: spark -0.9° at full throttle (knock failsafe set-up without VTEC drive). The code read this table only with knock control on, no knock board, the failsafe tables filled and VTEC off.

The same table in the other firmware type: [[P30 Knock Control Failsafe Retard (Low Cam)|P30-Knock-Control-Failsafe-Retard-(Low-Cam)]].

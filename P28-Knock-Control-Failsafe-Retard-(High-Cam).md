**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6DF0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7028) |
| Units | ° (shown = cell x 0.25) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out for each row of the high-cam maps when knock control falls back on a fixed retard (0x0D22 to 0x0D38, kept in 246h): only with knock control switched on (flag 227h.6), the knock input faulty (0EAh low nibble 0Fh, or 214h.7 set) and the crank period high byte 0C5h zero (0x0D08), which in the emulator held only above about 7300 rpm. All zero in the factory ROM, which has knock control off.

## In the emulator

With its values raised by a quarter: spark -0.8° at full throttle (knock failsafe set-up drive). The code read this table only with knock control on, no knock board and the failsafe tables filled, with knock control on, no knock board, the failsafe tables filled and VTEC off, with the P4.6 check bypassed and a knock retard above 7Fh, with the second retard curve, the P4.6 check bypassed and a knock retard above 7Fh.

The same table in the other firmware type: [[P30 Knock Control Failsafe Retard (High Cam)|P30-Knock-Control-Failsafe-Retard-(High-Cam)]].

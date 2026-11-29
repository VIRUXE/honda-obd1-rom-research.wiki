**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x58FA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x700A) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

Used in place of Minimum Ignition Advance (Low Cam) while flag 21Dh.4 is set (0x58C1). Among the instructions (0x58FA) in the ROM with number 230; do not use it on another ROM without checking.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Minimum Ignition Advance (Low Cam, Torque Reduction)|P28-Minimum-Ignition-Advance-(Low-Cam,-Torque-Reduction)]].

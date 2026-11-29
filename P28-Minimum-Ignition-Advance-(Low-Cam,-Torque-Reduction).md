**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6D58` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7014) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

Used in place of Minimum Ignition Advance (Low Cam) while flag 21Dh.4 is set (0x0F79). Its last byte, 0x6D6B, is also the address the start-up code adds a RAM address to (0x2817, 0x2939), which is why the listing puts a label there.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Minimum Ignition Advance (Low Cam, Torque Reduction)|P30-Minimum-Ignition-Advance-(Low-Cam,-Torque-Reduction)]].

**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6D44` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7014) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

The lowest ignition angle the engine computer will give after all corrections, for each row of the low-cam maps (read at 0x0F71 with row index 1C6h and fraction 1C2h, kept in 24Ch). In the P30 type this table lies among the instructions.

## In the emulator

With its values raised by a quarter: spark +1.7° at stall test (automatic drive).

The same table in the other firmware type: [[P30 Minimum Ignition Advance (Low Cam)|P30-Minimum-Ignition-Advance-(Low-Cam)]].

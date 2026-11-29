**obd1-p30.xdf**, category [[P30 Ignition|P30-Ignition]]. Address `0x73DE` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 11 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

Eleven rows the ROM uses in place of the first rows of the low-cam ignition map while exhaust gas recirculation is flowing (flag 219h.6) and also while fault 213h.3 is stored (0x0B5E); read at 0x0B73. All zero in the factory ROM, which has EGR switched off.

## In the emulator

With its values raised by a quarter: spark +0.5° at cruise low v2 (EGR set-up drive) and +0.5° at cruise low v (EGR set-up drive) (and in 1 more leg). The code read this table only with EGR switched on and its thresholds in the code opened.

The same table in the other firmware type: [[P28 Ignition Map (Low Cam, EGR On)|P28-Ignition-Map-(Low-Cam,-EGR-On)]].

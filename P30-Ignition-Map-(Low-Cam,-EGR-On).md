**obd1-p30.xdf**, category [[P30 Ignition|P30-Ignition]]. Address `0x73DE` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 11 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

Eleven rows the ROM uses in place of the first rows of the low-cam ignition map while exhaust gas recirculation is flowing (flag 219h.6, read from the code; the wiki calls it limp mode). All zero in the factory ROM, which has EGR switched off.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

The same table in the other firmware type: [[P28 Ignition Map (Low Cam, EGR On)|P28-Ignition-Map-(Low-Cam,-EGR-On)]].

**obd1-p28.xdf**, category [[P28 Ignition|P28-Ignition]]. Address `0x74E2` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 11 rows x 10 columns (rows: RPM at 0x7028; columns: MAP kPa at 0x7000) |
| Units | ° BTDC (shown = cell x 0.25 - 6) |
| How sure | Hand-named, read from the code |

Eleven rows the ROM uses in place of the first rows of the high-cam ignition map while exhaust gas recirculation is flowing. In the factory ROM EGR is switched off.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

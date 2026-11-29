**obd1-p28.xdf**, category [[P28 Fuel|P28-Fuel]]. Address `0x71F4` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | map, 11 rows x 10 columns (rows: RPM at 0x7014; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x column multiplier x 0.25) |
| How sure | Hand-named, read from the code |

Eleven rows the ROM uses in place of the first rows of the low-cam fuel map while exhaust gas recirculation is flowing. In the factory ROM EGR is switched off.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Fuel Map (Low Cam, EGR On)|P30-Fuel-Map-(Low-Cam,-EGR-On)]].

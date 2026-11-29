**obd1-p30.xdf**, category [[P30 Fuel|P30-Fuel]]. Address `0x71D6` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | map, 11 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) |
| Units | (shown = cell x column multiplier x 0.25) |
| How sure | Hand-named, read from the code |

Eleven rows the ROM uses in place of the first rows of the low-cam fuel map while exhaust gas recirculation is flowing (flag 219h.6, read from the code at 0x126B). It has a column multiplier row of its own (Fuel Map (Low Cam, EGR On) Column Multipliers), all 00 in the factory ROM, so it gives no fuel until that row is set: in the emulator, raising the cells alone changed nothing, and with the rows and multipliers of the low-cam map copied in the fuel matched the low-cam map. All zero in the factory ROM, which has EGR switched off.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and EGR set-up drives. The code read this table only with EGR switched on and its thresholds in the code opened.

The same table in the other firmware type: [[P28 Fuel Map (Low Cam, EGR On)|P28-Fuel-Map-(Low-Cam,-EGR-On)]].

**obd1-p28.xdf**, category [[P28 Closed Loop|P28-Closed-Loop]]. Address `0x61E7` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 6 words |
| Units | % (shown = stored / 327.68) |
| How sure | High |

This ROM keeps two sets of the closed-loop steps: this one is used while flag 216h.0 is set (the strap or debug switch that the P30 type calls the calibration set select); 30h bytes further on is the second set (0x1D3C to 0x1D5F). Values: 12 little-endian words, 6 for manual then 6 for automatic, same index as the integral step table: jump applied to the short-term correction 148h (8000h = 1.0) when the oxygen sensor switches (0x1D46, selected when the sensor state has just changed). Used while flag 216h.0 is set; the second set at 0x6217 while it is clear. The 72 bytes from 0x61E7 hold this table, the second integral step set (0x61FF) and the second proportional step set (0x6217). Name carried from the P30 type's table at 0x60D2 or 0x60EA; the layout and the two sets were read from this ROM's code.

## In the code

1B89 selects it when the sensor state has just changed (125h.1 set, 1B86) and PSWL.5 is clear; same index, offset and read at 1B93-1BA2, added or subtracted at 1BF5/1BFF, result in 148h at 1C68.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Closed Loop Proportional Step|P30-Closed-Loop-Proportional-Step]].

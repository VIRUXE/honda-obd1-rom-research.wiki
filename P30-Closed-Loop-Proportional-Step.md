**obd1-p30.xdf**, category [[P30 Closed Loop|P30-Closed-Loop]]. Address `0x60EA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 2 x 6 words |
| Units | % (shown = stored / 327.68) |
| How sure | High |

Values: 12 little-endian words, 6 for manual then 6 for automatic, same index as the integral step table: jump applied to the short-term correction 148h (8000h = 1.0) when the oxygen sensor switches. Only the first 24 bytes are read; the remaining 32 are zero filler.

## In the code

1B89 selects it when the sensor state has just changed (125h.1 set, 1B86) and PSWL.5 is clear; same index, offset and read at 1B93-1BA2, added or subtracted at 1BF5/1BFF, result in 148h at 1C68.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Closed Loop Proportional Step|P28-Closed-Loop-Proportional-Step]].

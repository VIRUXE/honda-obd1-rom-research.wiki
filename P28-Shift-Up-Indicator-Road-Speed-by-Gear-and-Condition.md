**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6C52` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 10 x 4 bytes |
| Units | km/h (shown = stored) |
| How sure | Medium |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 40 road-speed bytes (km/h): index = condition offset (0, 4, 8, 0Ch, 10h, 14h, 18h, 1Ch or 22h, chosen from coolant/intake temperature, vacuum flags and 216h.0) + gear - 1 (+2 in two cases); all FFh in stock. Named from the P30 type's table at 0x69BE; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

507E: ADD A,#tbl\_6c52 with A = condition offset + gear - 1; the byte is compared with road speed. Read on every pass of the shift-up code in the shift-up set-up (cover-p28/shift.bin). The P30 type's offsets were not traced again here.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and shift-up indicator set-up drives. The code read this table only with the shift-up indicator switched on.

The same table in the other firmware type: [[P30 Shift-Up Indicator Road Speed by Gear and Condition|P30-Shift-Up-Indicator-Road-Speed-by-Gear-and-Condition]].

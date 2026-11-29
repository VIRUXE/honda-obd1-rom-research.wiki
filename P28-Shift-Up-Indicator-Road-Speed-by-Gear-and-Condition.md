**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6C52` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 10 x 4 bytes |
| Units | km/h (shown = stored) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 40 road-speed bytes (km/h): index = condition offset (0, 4, 8, 0Ch, 10h, 14h, 18h, 1Ch or 22h, chosen from coolant/intake temperature, vacuum flags and 216h.0) + gear - 1 (+2 in two cases); all FFh in stock. Carried from the table at 0x69BE of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

4768: ADD A,#tbl\_69be with A = X1 offset + gear 24Fh - 1 (4740-4763), byte stored in 3A9h and compared with road speed 0B4h at 4795 (flag 22Fh.6), which with neutral switch 211h.5 and brake 211h.4 timers decides P0.5 at 47E8.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Shift-Up Indicator Road Speed by Gear and Condition|P30-Shift-Up-Indicator-Road-Speed-by-Gear-and-Condition]].

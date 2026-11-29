**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x69BE` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 10 x 4 bytes |
| Units | km/h (shown = stored) |
| How sure | Medium |

Values: 40 road-speed bytes (km/h): index = condition offset (0, 4, 8, 0Ch, 10h, 14h, 18h, 1Ch or 22h, chosen from coolant/intake temperature, vacuum flags and 216h.0) + gear - 1 (+2 in two cases); all FFh in stock.

## In the code

4768: ADD A,#tbl\_69be with A = X1 offset + gear 24Fh - 1 (4740-4763), byte stored in 3A9h and compared with road speed 0B4h at 4795 (flag 22Fh.6), which with neutral switch 211h.5 and brake 211h.4 timers decides P0.5 at 47E8.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the shift-up indicator switched on.

The same table in the other firmware type: [[P28 Shift-Up Indicator Road Speed by Gear and Condition|P28-Shift-Up-Indicator-Road-Speed-by-Gear-and-Condition]].

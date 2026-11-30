**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x69DA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 2 x 6 bytes |
| Units | km/h (shown = stored) |
| How sure | High |

The rest of the shift-up lamp speeds (see the main table): rows of six, picked when the steady-cruise flag 22Eh.7 is set and 22Dh.2 has been clear for the countdown 2CCh: 'Strap On' and 'Strap Off' by calibration-set strap 216h.0. 'Gear 3 (Alt)' replaces Gear 3 when 22Fh.1 is latched (2nd gear reached after vacuum flag 22Dh.1 held for the countdown 2C9h), 'Gear 4 (Alt)' replaces Gear 4 when 22Fh.2 is latched (the same in 3rd). 22Eh.7 needs manifold vacuum 0A6h above FFh, fixed in the code, so stock code never reads these. All FFh in stock. Traced at 0x4649-0x4772. Values: road-speed bytes (km/h) at which the lamp lights; all FFh in stock.

## In the code

4768: ADD A,#tbl\_69be with A = X1 offset + gear 24Fh - 1 (4740-4763), byte stored in 3A9h and compared with road speed 0B4h at 4795 (flag 22Fh.6), which with neutral switch 211h.5 and brake 211h.4 timers decides P0.5 at 47E8.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the shift-up indicator switched on.

The same table in the other firmware type: [[P28 Shift-Up Indicator Road Speed (Cruise)|P28-Shift-Up-Indicator-Road-Speed-(Cruise)]].

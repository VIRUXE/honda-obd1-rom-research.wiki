**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6C6E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 6 bytes |
| Units | km/h (shown = stored) |
| How sure | High |

The rest of the shift-up lamp speeds (see the main table): rows of six, picked when the steady-cruise flag 22Eh.7 is set and 22Dh.2 has been clear for the countdown 2DBh: 'Strap On' and 'Strap Off' by calibration-set strap 216h.0. 'Gear 3 (Alt)' replaces Gear 3 when 22Fh.1 is latched (2nd gear reached after vacuum flag 22Dh.1 held for the countdown 2D8h), 'Gear 4 (Alt)' replaces Gear 4 when 22Fh.2 is latched (the same in 3rd). 22Eh.7 needs manifold vacuum 0BEh above FFh, fixed in the code, so stock code never reads these. All FFh in stock. Traced at 0x4F65-0x5088. Values: road-speed bytes (km/h) at which the lamp lights; all FFh in stock. Named from the P30 type's table at 0x69BE; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

507E: ADD A,#tbl\_6c52 with A = condition offset + gear - 1; the byte is compared with road speed. Read on every pass of the shift-up code in the shift-up set-up (cover-p28/shift.bin). The P30 type's offsets were not traced again here.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and shift-up indicator set-up drives. The code read this table only with the shift-up indicator switched on.

The same table in the other firmware type: [[P30 Shift-Up Indicator Road Speed (Cruise)|P30-Shift-Up-Indicator-Road-Speed-(Cruise)]].

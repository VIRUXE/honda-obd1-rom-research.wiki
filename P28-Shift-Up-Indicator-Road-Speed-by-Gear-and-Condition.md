**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6C52` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 7 x 4 bytes |
| Units | km/h (shown = stored) |
| How sure | High |

Row names: Clt is coolant, IAT intake air, Strap the calibration-set strap. The road speed above which the shift-up lamp (P0.5) comes on, read at 0x5083: a row per selection, a column per gear (gear 251h; neutral uses Gear 1, 5th reads nothing). The code picks the row: 'Clt+IAT FFh' when coolant 0D9h and intake 0D8h both read FFh; 'Clt FFh' when coolant reads FFh and vacuum flag 22Dh.0 (manifold vacuum 0BEh below set point 1 of the hysteresis table) has been clear for the countdown 2DBh, 'Clt+Strap' the same with calibration-set strap 216h.0 on and peak flag 226h.6 off (while the countdown runs, 'Normal'); with coolant below FFh: 'Strap+Load' when the strap is on and vacuum flag 22Dh.2 was set within the countdown 2DBh, 'Strap+Light' when it was not, 'Normal' with the strap off. 'Peak+Cruise' needs 226h.6 (the trip's peak road speed above FFh) and the steady-cruise flag 22Eh.7, both compared against FFh fixed in the code, so stock code never selects it; the coolant rows only at a coolant reading of FFh. The two cruise rows follow in their own item. All FFh in stock (lamp never lit). In the emulator, with the lamp switched on and a warm drive, every lookup was in the 'Strap+Load' row (0x6C66-0x6C69): the strap reads on, and the stock hysteresis table (all FFh) keeps 22Dh.2 set. Traced at 0x4F65-0x5088. Values: road-speed bytes (km/h) at which the lamp lights; all FFh in stock. Named from the P30 type's table at 0x69BE; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

507E: ADD A,#tbl\_6c52 with A = condition offset + gear - 1; the byte is compared with road speed. Read on every pass of the shift-up code in the shift-up set-up (cover-p28/shift.bin). The P30 type's offsets were not traced again here.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and shift-up indicator set-up drives. The code read this table only with the shift-up indicator switched on.

The same table in the other firmware type: [[P30 Shift-Up Indicator Road Speed by Gear and Condition|P30-Shift-Up-Indicator-Road-Speed-by-Gear-and-Condition]].

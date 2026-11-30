**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x69BE` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 7 x 4 bytes |
| Units | km/h (shown = stored) |
| How sure | High |

Row names: Clt is coolant, IAT intake air, Strap the calibration-set strap. The road speed above which the shift-up lamp (P0.5) comes on, read at 0x476D: a row per selection, a column per gear (gear 24Fh; neutral uses Gear 1, 5th reads nothing). The code picks the row: 'Clt+IAT FFh' when coolant 0C1h and intake 0C0h both read FFh; 'Clt FFh' when coolant reads FFh and vacuum flag 22Dh.0 (manifold vacuum 0A6h below set point 1 of the hysteresis table) has been clear for the countdown 2CCh, 'Clt+Strap' the same with calibration-set strap 216h.0 on and peak flag 225h.6 off (while the countdown runs, 'Normal'); with coolant below FFh: 'Strap+Load' when the strap is on and vacuum flag 22Dh.2 was set within the countdown 2CCh, 'Strap+Light' when it was not, 'Normal' with the strap off. 'Peak+Cruise' needs 225h.6 (the trip's peak road speed above FFh) and the steady-cruise flag 22Eh.7, both compared against FFh fixed in the code, so stock code never selects it; the coolant rows only at a coolant reading of FFh. The two cruise rows follow in their own item. All FFh in stock (lamp never lit). In the emulator, with the lamp switched on and a warm drive, every lookup was in the 'Strap+Load' row (0x69D2-0x69D5): the strap reads on, and the stock hysteresis table (all FFh) keeps 22Dh.2 set. Traced at 0x4649-0x4772. Values: road-speed bytes (km/h) at which the lamp lights; all FFh in stock.

## In the code

4768: ADD A,#tbl\_69be with A = X1 offset + gear 24Fh - 1 (4740-4763), byte stored in 3A9h and compared with road speed 0B4h at 4795 (flag 22Fh.6), which with neutral switch 211h.5 and brake 211h.4 timers decides P0.5 at 47E8.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the shift-up indicator switched on.

The same table in the other firmware type: [[P28 Shift-Up Indicator Road Speed by Gear and Condition|P28-Shift-Up-Indicator-Road-Speed-by-Gear-and-Condition]].

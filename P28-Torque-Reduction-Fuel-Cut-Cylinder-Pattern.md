**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x67B6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 6 bytes |
| Units | as stored |
| How sure | Medium |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 6 bytes, one per request level 2..7 (index = level - 2). Each byte is a mask over 8 consecutive injection events, bit set = that injection is skipped: 00h, 00h, 11h (1 in 4), 55h (1 in 2), 77h (3 in 4), FFh (all). Named from the P30 type's table at 0x65C6; the reads were traced again in this ROM's code. Values shown as stored.

## In the code

1207..1218: when 19Eh is 8 or less, DP = tbl\_67b6 + level - 2 (r1, the request level of 1152..11F9) ; LCB A,[DP] ; STB A,19Dh. The whole block needs 216h.5 (option 6100h in test mode, or strap 3C7h bit 7 with 60F2h = 0), inline thresholds that are FFh here, and flag 21Ah.6, which 4E19..4E38 set only after port pin P4.6 reads low. The emulator used does not read P4.6, so this table was not reached; with that one test bypassed as well it was read (level 2). That the requester is a traction-control type unit is inferred, not shown.

## In the emulator

With its values raised by a quarter: injector time -25 % at lift off (torque reduction level-2 set-up with the P4.6 check bypassed drive) and -20 % at full throttle (torque reduction level-2 set-up with the P4.6 check bypassed drive) (and in 1 more leg); dwell -10 % at cruise rich (torque reduction level-2 set-up with the P4.6 check bypassed drive) and -9 % at load (torque reduction level-2 set-up with the P4.6 check bypassed drive) (and in 4 more legs). The code read this table only with torque reduction requested at level 2 and the P4.6 check bypassed.

The same table in the other firmware type: [[P30 Torque Reduction Fuel Cut Cylinder Pattern|P30-Torque-Reduction-Fuel-Cut-Cylinder-Pattern]].

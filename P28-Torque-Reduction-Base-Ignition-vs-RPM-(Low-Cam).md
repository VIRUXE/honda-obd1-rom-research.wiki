**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x67FD` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° BTDC (shown = stored x 0.25 - 6) |
| How sure | Medium |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: base ignition byte stored in 248h in place of the 2-D map lookup (map scale, byte x 0.25 - 6 deg); stock all FFh (unused). Breakpoints: engine speed, low-cam rpm code 236h, 22 points. Named from the P30 type's table at 0x660D; the reads were traced again in this ROM's code.

## In the code

0BCA..0BD2: with 21Dh.4 set and 21Fh.1 clear (low cam) LB A,238h ; MOV X1,#tbl\_67fd ; CAL 5839 ; STB A,248h. Same feature and same limits of evidence as 67D1h; needs P4.6 (4E29), not reached in the emulator used.

## In the emulator

With its values raised by a quarter: spark -10.9° at cruise rich (torque reduction level-2 set-up with the P4.6 check bypassed drive) and -10.9° at cruise lean (torque reduction level-2 set-up with the P4.6 check bypassed drive) (and in 4 more legs); dwell -3 % at load (torque reduction level-2 set-up with the P4.6 check bypassed drive) and -2 % at tip in (torque reduction level-2 set-up with the P4.6 check bypassed drive) (and in 3 more legs). The code read this table only with torque reduction requested at level 2 and the P4.6 check bypassed.

The same table in the other firmware type: [[P30 Torque Reduction Base Ignition vs RPM (Low Cam)|P30-Torque-Reduction-Base-Ignition-vs-RPM-(Low-Cam)]].

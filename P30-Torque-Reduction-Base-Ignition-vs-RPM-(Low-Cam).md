**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x660D` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° BTDC (shown = stored x 0.25 - 6) |
| How sure | Medium |

Values: base ignition byte that replaces the map value in 244h (map scale, byte x 0.25 - 6 deg); stock all FFh (unused). Breakpoints: engine speed, low-cam rpm code 236h, 22 points.

## In the code

0B83..0B8C: with 21Dh.4 set and 21Fh.1 clear (low cam) LB A,236h ; MOV X1,#tbl\_660d ; VCAL 0 ; STB A,244h. Same feature and same limits of evidence as 65E1; 21Fh.1 selects between the two. Placeholder shape is wrong: it is a 22-pair curve.

## In the emulator

With its values raised by a quarter: spark -10.9° at cruise rich (torque reduction level-2 set-up drive) and -10.9° at cruise lean (torque reduction level-2 set-up drive) (and in 4 more legs); dwell -3 % at load (torque reduction level-2 set-up drive) and -2 % at tip in (torque reduction level-2 set-up drive) (and in 3 more legs). The code read this table only with torque reduction requested at level 2.

The same table in the other firmware type: [[P28 Torque Reduction Base Ignition vs RPM (Low Cam)|P28-Torque-Reduction-Base-Ignition-vs-RPM-(Low-Cam)]].

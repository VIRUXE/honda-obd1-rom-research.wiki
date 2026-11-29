**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x67D1` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 22 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) |
| Units | ° BTDC (shown = stored x 0.25 - 6) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: base ignition byte that replaces the map value in 244h (map scale, byte x 0.25 - 6 deg); stock all FFh (unused). Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 22 points. Carried from the table at 0x65E1 of the P30 type, whose code this was read from (the tables were paired by code 4, order); the RAM addresses named are that ROM's.

## In the code

0B36 JBS 21Dh.4 -&gt; 0B7E: LB A,0AAh ; MOV X1,#tbl\_65e1 ; (21Fh.1 set) VCAL 0 ; STB A,244h instead of the 2-D lookup at 0B78. 21Dh.4 is the copy of 11Dh.4, set at 1137 when the request level 1CAh from analog input ADCR5H (0BFh) / P4.6 is 2 or more (107C..1164); the same state cuts cylinders with the masks at 65C6h (1143..1154, 0594..05A5). What sends the request (traction control or similar) is not shown by the code; the whole block needs option flag 116h.5 and inline thresholds that are FFh here. Placeholder shape is wrong: it is a 22-pair curve.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Torque Reduction Base Ignition vs RPM (High Cam)|P30-Torque-Reduction-Base-Ignition-vs-RPM-(High-Cam)]].

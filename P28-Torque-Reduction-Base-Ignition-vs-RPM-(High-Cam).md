**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x67D1` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 22 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) |
| Units | ° BTDC (shown = stored x 0.25 - 6) |
| How sure | Medium |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: base ignition byte stored in 248h in place of the 2-D map lookup (map scale, byte x 0.25 - 6 deg); stock all FFh (unused). Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 22 points. Named from the P30 type's table at 0x65E1; the reads were traced again in this ROM's code.

## In the code

0B64 JBS 21Dh.4 -&gt; 0BC2: LB A,0C2h (linear rpm code) ; MOV X1,#tbl\_67d1 ; (21Fh.1 set) CAL 5839 ; 0BD2 STB A,248h instead of the 2-D lookup at 0BB1. 21Dh.4 is the copy of 125h.4, set at 11FB when the request level 19Ch from analog input ADCR5H (0D7h) is 2 or more. Needs flag 21Ah.6, set only after port pin P4.6 reads low (4E29): not reached in the emulator used. What sends the request (traction control or similar) is not shown by the code.

## In the emulator

With its values raised by a quarter: spark -1.0° at full throttle (torque reduction level-2 set-up with the P4.6 check bypassed drive); dwell -1 % at full throttle (torque reduction level-2 set-up with the P4.6 check bypassed drive). The code read this table only with torque reduction requested at level 2 and the P4.6 check bypassed.

The same table in the other firmware type: [[P30 Torque Reduction Base Ignition vs RPM (High Cam)|P30-Torque-Reduction-Base-Ignition-vs-RPM-(High-Cam)]].

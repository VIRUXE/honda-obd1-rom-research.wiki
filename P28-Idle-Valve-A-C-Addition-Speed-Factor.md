**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6AD8` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: 5 pairs (rpm code, factor byte); factor / 128 multiplies the A/C addition. Stock FFh above 80h (2000 rpm), C0h at 66h, 80h from 53h down. Breakpoints: engine speed (low-cam rpm code 238h).

## In the code

Same table as the P30 type's 6862h (hint confirmed). 31E0..31ED: MOV X1,#6AD8h ; LB A,238h ; CAL 5839 ; multiplied by twice the value from 6ABAh/6AC9h (SLL at 31DE, MUL at 31ED); the high word plus [37Eh] goes into 282h (3224), the A/C term of the valve command.

## In the emulator

With its values raised by a quarter: idle valve duty +0.6 points at idle ac.

The same table in the other firmware type: [[P30 Idle Valve A/C Addition Speed Factor|P30-Idle-Valve-A-C-Addition-Speed-Factor]].

**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6862` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the A/C addition. Breakpoints: engine speed (low-cam rpm code).

## In the code

2CCB/2CD0: VCAL 0 with 236h, multiplied at 2CD7 by twice the value from 6844h/6853h; the high word goes into 266h (2D0E), the A/C term of the valve command.

## In the emulator

With its values raised by a quarter: idle valve duty +0.6 points at idle ac.

The same table in the other firmware type: [[P28 Idle Valve A/C Addition Speed Factor|P28-Idle-Valve-A-C-Addition-Speed-Factor]].

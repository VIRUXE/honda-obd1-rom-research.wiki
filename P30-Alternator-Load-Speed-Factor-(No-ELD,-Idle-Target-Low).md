**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x67D2` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

## In the code

2C1D: used when 217h.6 is clear and 258h is 964h or more (target 780 rpm or less); same use as 67C6h. Stock bytes equal 67BAh.

## In the emulator

With its values raised by a quarter: idle valve duty +1.0 points at low battery (no-ELD strap set-up drive) and +0.9 points at idle again (no-ELD strap set-up drive) (and in 3 more legs). The code read this table only with the no-ELD strap set, with the torque reduction input switched on, with torque reduction requested at level 2, with torque reduction and the knock failsafe.

The same table in the other firmware type: [[P28 Alternator Load Speed Factor (No ELD, Idle Target Low)|P28-Alternator-Load-Speed-Factor-(No-ELD,-Idle-Target-Low)]].

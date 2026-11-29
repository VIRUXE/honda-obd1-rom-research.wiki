**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x67DE` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

## In the code

2C12: replaces the ELD set when 217h.6 is clear (2C0F) and 258h is below 964h; same use as 67C6h (2C25, 2C29). Stock bytes equal 67C6h.

## In the emulator

With its values raised by a quarter: idle valve duty +0.8 points at load (no-ELD strap set-up drive) and +0.8 points at cruise rich (no-ELD strap set-up drive) (and in 7 more legs). The code read this table only with the no-ELD strap set, with the torque reduction input switched on, with torque reduction requested at level 2, with torque reduction and the knock failsafe.

The same table in the other firmware type: [[P28 Alternator Load Speed Factor (No ELD, Idle Target High)|P28-Alternator-Load-Speed-Factor-(No-ELD,-Idle-Target-High)]].

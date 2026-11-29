**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6820` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128.

## In the code

2C20/2C36: VCAL 1 on the product from 67D2h, then as 680Eh. The placeholder input (engine speed) is wrong.

## In the emulator

With its values raised by a quarter: idle valve duty +0.5 points at low battery (no-ELD strap set-up drive) and +0.5 points at idle again (no-ELD strap set-up drive). The code read this table only with the no-ELD strap set, with the torque reduction input switched on, with torque reduction requested at level 2, with torque reduction and the knock failsafe.

The same table in the other firmware type: [[P28 Idle Valve Alternator Load Addition (No ELD, Target Low)|P28-Idle-Valve-Alternator-Load-Addition-(No-ELD,-Target-Low)]].

**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A56` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128. Carried from the table at 0x67EA of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2C0C/2C36: VCAL 1 on the product from 67AEh, then as 680Eh (5E23, 2C3A, 268h).

## In the emulator

With its values raised by a quarter: idle valve duty +0.5 points at idle brake (second warm drive) and +0.4 points at stop in gear (automatic drive) (and in 2 more legs).

The same table in the other firmware type: [[P30 Idle Valve Alternator Load Addition (ELD, Target Low)|P30-Idle-Valve-Alternator-Load-Addition-(ELD,-Target-Low)]].

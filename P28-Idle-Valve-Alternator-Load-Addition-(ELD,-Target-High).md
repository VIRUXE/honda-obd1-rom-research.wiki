**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A7A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128. Carried from the table at 0x680E of the P30 type, whose code this was read from (the tables were paired by code 10, order); the RAM addresses named are that ROM's.

## In the code

2BF6/2C36: VCAL 1 on the product from 67C6h; the result is scaled by the coolant curve 5E3Eh (5E23), halved when P0.2 is set (2C3A) and slewed into 268h, which is added to the valve command (315A). Paired with 67C6h. The placeholder input (coolant temperature) is wrong.

## In the emulator

With its values raised by a quarter: idle valve duty +0.8 points at after start (cold drive) and +0.6 points at cold tip in (cold drive) (and in 5 more legs).

The same table in the other firmware type: [[P30 Idle Valve Alternator Load Addition (ELD, Target High)|P30-Idle-Valve-Alternator-Load-Addition-(ELD,-Target-High)]].

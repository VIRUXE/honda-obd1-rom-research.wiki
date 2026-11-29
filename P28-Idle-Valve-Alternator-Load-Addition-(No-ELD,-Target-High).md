**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A9E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128. Carried from the table at 0x6832 of the P30 type, whose code this was read from (the tables were paired by code 10, order); the RAM addresses named are that ROM's.

## In the code

2C15/2C36: VCAL 1 on the product from 67DEh, then as 680Eh. The placeholder input (engine speed) is wrong: the breakpoints are the FR signal times the speed factor.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Idle Valve Alternator Load Addition (No ELD, Target High)|P30-Idle-Valve-Alternator-Load-Addition-(No-ELD,-Target-High)]].

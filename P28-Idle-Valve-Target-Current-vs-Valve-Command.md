**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6BFC` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 8 x 2 words |
| Units | per column: Valve command (%): %; Target current (V at the sense input): V |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: target coil current word 25Ah; 8 entries of (command word, current word), low byte first. Breakpoints: idle valve command word 25Ch (0..3FFFh). Carried from the table at 0x6968 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

31C0..31C8: command 25Ch is interpolated by 4EFE (word/word curve) and stored in 25Ah, the target that the current loop at 2889 compares with the scaled AI4 sample (table 6988) and that the valve fault check at 3C5E reads.

## In the emulator

With its values raised by a quarter: spark +0.5° at stall test (automatic drive); idle valve duty +3.8 points at low battery and +3.8 points at cold cruise (cold drive) (and in 43 more legs).

The same table in the other firmware type: [[P30 Idle Valve Target Current vs Valve Command|P30-Idle-Valve-Target-Current-vs-Valve-Command]].

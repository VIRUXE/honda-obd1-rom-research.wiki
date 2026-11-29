**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6968` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 8 x 2 words |
| Units | per column: Valve command (%): %; Target current (V at the sense input): V |
| How sure | High |

Values: target coil current word 25Ah; 8 entries of (command word, current word), low byte first. Breakpoints: idle valve command word 25Ch (0..3FFFh). Values shown as stored.

## In the code

31C0..31C8: command 25Ch is interpolated by 4EFE (word/word curve) and stored in 25Ah, the target that the current loop at 2889 compares with the scaled AI4 sample (table 6988) and that the valve fault check at 3C5E reads.

## In the emulator

With its values raised by a quarter: idle valve duty +6.9 points at cold lift off (cold drive) and +3.8 points at low battery (and in 43 more legs).

The same table in the other firmware type: [[P28 Idle Valve Target Current vs Valve Command|P28-Idle-Valve-Target-Current-vs-Valve-Command]].

**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6BC2` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | (shown = stored / 128) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: multiplier byte / 128 (80h = 1.00 at F2h, 96h = 1.17 at 91h). Breakpoints: barometric sample 0A4h (2 points, clamped). Carried from the table at 0x692E of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

3165..316B: VCAL 2 with 0A4h stores 290h; 318F..319F multiply the valve command by 290h / 128 and 3183..318D use its low 7 bits to weight the altitude term 272h before the sum goes to 25Ch.

## In the emulator

With its values raised by a quarter: idle valve duty +13.0 points at cold lift off (cold drive) and +11.9 points at cold idle (cold drive) (and in 42 more legs).

The same table in the other firmware type: [[P30 Idle Valve Barometric Correction Factor|P30-Idle-Valve-Barometric-Correction-Factor]].

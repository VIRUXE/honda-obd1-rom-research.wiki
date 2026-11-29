**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x692E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: multiplier byte / 128 (80h = 1.00 at F2h, 96h = 1.17 at 91h). Breakpoints: barometric sample 0A4h (2 points, clamped).

## In the code

3165..316B: VCAL 2 with 0A4h stores 290h; 318F..319F multiply the valve command by 290h / 128 and 3183..318D use its low 7 bits to weight the altitude term 272h before the sum goes to 25Ch.

## In the emulator

With its values raised by a quarter: idle valve duty +13.2 points at cold tip in (cold drive) and +13.2 points at cold lift off (cold drive) (and in 42 more legs).

The same table in the other firmware type: [[P28 Idle Valve Barometric Correction Factor|P28-Idle-Valve-Barometric-Correction-Factor]].

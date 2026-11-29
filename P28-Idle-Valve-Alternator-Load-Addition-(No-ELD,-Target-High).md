**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A9E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch). Breakpoints: alternator load = FR signal x speed factor / 128. Named from the P30 type's table at 0x6832; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

30E8: X2 = tbl\_6a9e with 6A4Ah; VCAL 0 at 310B on the product of the FR signal 0E1h and the speed factor. Read in the no-ELD set-up; raising it raised the idle valve duty at idle.

## In the emulator

With its values raised by a quarter: idle valve duty +0.4 points at idle (no-ELD set-up drive). The code read this table only without an electrical load detector.

The same table in the other firmware type: [[P30 Idle Valve Alternator Load Addition (No ELD, Target High)|P30-Idle-Valve-Alternator-Load-Addition-(No-ELD,-Target-High)]].

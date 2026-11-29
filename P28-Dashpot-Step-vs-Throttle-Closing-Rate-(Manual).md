**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6B17` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 2 triplets (rate byte, little-endian word), input clamped to 08h..40h: step added to the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: throttle movement per sample, 0BDh. Carried from the table at 0x68A1 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2D8E when 216h.3 is clear (manual); same use as 689Bh (VCAL 3 at 2D93, 262h at 2DA5/2DAA).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Dashpot Step vs Throttle Closing Rate (Manual)|P30-Dashpot-Step-vs-Throttle-Closing-Rate-(Manual)]].

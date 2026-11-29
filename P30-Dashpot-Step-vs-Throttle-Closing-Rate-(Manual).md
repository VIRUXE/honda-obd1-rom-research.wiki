**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x68A1` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: 2 triplets (rate byte, little-endian word), input clamped to 08h..40h: step added to the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: throttle movement per sample, 0BDh.

## In the code

2D8E when 216h.3 is clear (manual); same use as 689Bh (VCAL 3 at 2D93, 262h at 2DA5/2DAA).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Dashpot Step vs Throttle Closing Rate (Manual)|P28-Dashpot-Step-vs-Throttle-Closing-Rate-(Manual)]].

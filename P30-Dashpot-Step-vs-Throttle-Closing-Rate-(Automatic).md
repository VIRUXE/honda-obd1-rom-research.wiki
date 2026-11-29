**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x689B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: 2 triplets (rate byte, little-endian word), input clamped to 08h..40h: step added to the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: throttle movement per sample, 0BDh.

## In the code

2D88 when 216h.3 is set; VCAL 3 with 0BDh at 2D93 gives er3, which 2DA5 adds to 262h every 3 ticks (2E1h) while the car moves (21Ah.3) and the throttle is not opening (21Bh.1 clear), and 2DAA subtracts while it opens.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Dashpot Step vs Throttle Closing Rate (Automatic)|P28-Dashpot-Step-vs-Throttle-Closing-Rate-(Automatic)]].

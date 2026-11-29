**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x69A5` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: 6 triplets (temperature byte, little-endian word): idle valve opening word added to the base opening 264h (same units as the valve command). Stock 0180h cold to 0200h hot. Breakpoints: intake air temperature (0D8h).

## In the code

3554..3577: on the path that presets the feedback integrator 288h (228h.5 set, 21Ah.3 clear, 21Ah.0 set), when timer 2E7h is zero: 2E7h = 14h ; MOV X1,#69A5h ; LB A,0D8h ; VCAL 0 ; L A,X2 (264h) ; VCAL 5 adds; 3578..3582 add the learned value [30Ch] and the alternator term 268h and store 288h/28Ah. Used when 21Bh.0 is clear (A/C clutch off, P0.0 at 4C4E). What 228h.5 and 21Ah.0 stand for was not traced, so the open-loop label is a reading. Placeholder input is right.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Valve Open-Loop Air Addition vs Intake Air Temp|P30-Idle-Valve-Open-Loop-Air-Addition-vs-Intake-Air-Temp]].

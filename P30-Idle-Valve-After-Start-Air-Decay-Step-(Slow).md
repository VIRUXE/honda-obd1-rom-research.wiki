**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x690A` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % per firing (shown = stored / 163.83) |
| How sure | High |

Values: word subtracted from the after-start air 27Ch per pass. Breakpoints: coolant temperature. Values shown as stored.

## In the code

30DF..30E8: same lookup as the fast table (0C1h, VCAL 1, subtracted from 27Ch), chosen when idle feedback is off (228h.5 clear) or rpm code 236h is below 292h.

## In the emulator

With its values raised by a quarter: idle valve duty +4.5 points at cold lift off (cold drive) and -1.2 points at idle in gear (automatic drive) (and in 10 more legs).

The same table in the other firmware type: [[P28 Idle Valve After-Start Air Decay Step (Slow)|P28-Idle-Valve-After-Start-Air-Decay-Step-(Slow)]].

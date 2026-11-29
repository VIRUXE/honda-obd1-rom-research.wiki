**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6B9E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % per firing (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: word subtracted from the after-start air 27Ch per pass. Breakpoints: coolant temperature. Carried from the table at 0x690A of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

30DF..30E8: same lookup as the fast table (0C1h, VCAL 1, subtracted from 27Ch), chosen when idle feedback is off (228h.5 clear) or rpm code 236h is below 292h.

## In the emulator

With its values raised by a quarter: idle valve duty -1.2 points at cold idle (cold drive) and -1.1 points at idle in gear (automatic drive) (and in 16 more legs).

The same table in the other firmware type: [[P30 Idle Valve After-Start Air Decay Step (Slow)|P30-Idle-Valve-After-Start-Air-Decay-Step-(Slow)]].

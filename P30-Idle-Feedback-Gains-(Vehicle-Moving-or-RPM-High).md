**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6759` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 3 words |
| Units | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) |
| How sure | Medium |

Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Values shown as stored.

## In the code

Selected at 2F83 when 21Ah.3 is set (road speed above 5 km/h, 2AAB/5E0E), when the throttle is open with rpm above target (2F3B), or when rpm is above target by more than curve 5D8F with countdown 296h running (2F74..2F82); consumed by 2FED..300D.

## In the emulator

With its values raised by a quarter: idle valve duty +4.4 points at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Idle Feedback Gains (Vehicle Moving or RPM High)|P28-Idle-Feedback-Gains-(Vehicle-Moving-or-RPM-High)]].

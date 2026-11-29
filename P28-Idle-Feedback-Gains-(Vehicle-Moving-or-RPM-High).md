**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6993` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 3 words |
| Units | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x6759 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

Selected at 2F83 when 21Ah.3 is set (road speed above 5 km/h, 2AAB/5E0E), when the throttle is open with rpm above target (2F3B), or when rpm is above target by more than curve 5D8F with countdown 296h running (2F74..2F82); consumed by 2FED..300D.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Feedback Gains (Vehicle Moving or RPM High)|P30-Idle-Feedback-Gains-(Vehicle-Moving-or-RPM-High)]].

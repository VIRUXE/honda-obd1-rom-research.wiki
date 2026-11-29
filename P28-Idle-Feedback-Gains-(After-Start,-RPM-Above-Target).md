**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x698D` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 3 words |
| Units | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x6753 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

Selected at 2F4F when the car is stationary (21Ah.3 clear), 21Ah.0 clear, run timer 0E9h &lt; 14h and crank period below target 258h (21Ah.5); consumed by 2FED..300D like the other gain sets.

## In the emulator

With its values raised by a quarter: spark +0.5° at stall test (automatic drive).

The same table in the other firmware type: [[P30 Idle Feedback Gains (After Start, RPM Above Target)|P30-Idle-Feedback-Gains-(After-Start,-RPM-Above-Target)]].

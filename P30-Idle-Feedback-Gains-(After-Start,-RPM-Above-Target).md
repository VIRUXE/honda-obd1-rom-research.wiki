**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6753` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 3 words |
| Units | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) |
| How sure | Medium |

Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Values shown as stored.

## In the code

Selected at 2F4F when the car is stationary (21Ah.3 clear), 21Ah.0 clear, run timer 0E9h &lt; 14h and crank period below target 258h (21Ah.5); consumed by 2FED..300D like the other gain sets.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Feedback Gains (After Start, RPM Above Target)|P28-Idle-Feedback-Gains-(After-Start,-RPM-Above-Target)]].

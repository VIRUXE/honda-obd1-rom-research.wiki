**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x675F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 3 words |
| Units | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) |
| How sure | Medium |

Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Values shown as stored.

## In the code

DP is preset to it at 2F29 and kept when the throttle is open with rpm below target (5D33, 218h.2 set, 21Ah.5 clear) or just after start with rpm below target (2F4C); 2FED..300D multiply the words by 0B0h/0B2h and 3012..3040 add them to the idle integrator 284h, which ends in valve command 25Ch.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Feedback Gains (Default)|P28-Idle-Feedback-Gains-(Default)]].

**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6C1C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 8 x 2 words |
| Units | per column: On-time (µs): µs; Factor: stored/32768 |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 8 pairs of little-endian words (on-time descending, factor); factor / 32768 multiplies the coil-current sample 0CCh (ADCR4). Breakpoints: idle valve PWM on-time, word 0C8h (timer counts, period A00h). Carried from the table at 0x6988 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. The on-time is in counts of 0.8 us of a 2.048 ms period (about 488 Hz).

## In the code

286D loads 0C8h, CAL 4efe interpolates the word pairs, 2875 multiplies by 0CCh and stores the measured valve current in 3CEh; 2889 compares it with the target current 25Ah to move the on-time 0C8h (added to TMR1 at 0148). The wiki lists 6988h as 'something to do with IACV pulse'.

## In the emulator

With its values raised by a quarter: idle valve duty -4.8 points at lift off and -4.6 points at after start (cold drive) (and in 43 more legs).

The same table in the other firmware type: [[P30 Idle Valve Current Sense Scale vs PWM On-Time|P30-Idle-Valve-Current-Sense-Scale-vs-PWM-On-Time]].

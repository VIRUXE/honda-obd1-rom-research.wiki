**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6639` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 2 bytes |
| Units | V (shown = stored x 5 / 256) |
| How sure | High |

Values: 5 byte pairs (level used while the flag is set, level used while clear): [0-1] alternator FR signal 0C5h, flag 22Ah.0 set above F0h, cleared at or below E0h; [2-3] low-cam rpm code, 22Ah.1 set above 73h, cleared at 66h; [4-5] low-cam rpm code, 22Ah.2 set above E0h, cleared at DDh; [6-7] filtered ELD signal 0F7h, 22Ah.3 set below 30h, cleared at 38h; [8-9] ELD signal, 22Ah.4 set below 70h, cleared at 78h.

## In the code

2AB1..56E9 run the comparator array CAL 5277 three times with inputs 0C5h (ADCR2H), 236h and 0F7h. 22Ah.0 blocks the alternator step at 2C4A, 22Ah.1 enables the deceleration valve opening (2EA4), 22Ah.2 forces the fixed command 11EBh (2E6F), 22Ah.3 and 22Ah.4 raise the idle target to 810 and 750 rpm (5E7F, 5E97).

## In the emulator

With its values raised by a quarter: spark +1.9° at stop in gear (automatic drive) and +1.8° at idle in gear (automatic drive) (and in 6 more legs); idle valve duty +5.3 points at full throttle (second warm drive) and +5.2 points at full throttle (and in 26 more legs).

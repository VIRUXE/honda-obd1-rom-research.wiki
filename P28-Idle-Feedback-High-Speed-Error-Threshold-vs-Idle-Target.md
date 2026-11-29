**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6965` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: as stored) |
| Units | µs per rev (shown = stored x 32) |
| How sure | High |

The last entry, a period of 0, is the end mark of the list; TunerPro shows its speed as -2147483648. Values: crank period error word (units of 0CAh): with the speed above target by more than this and countdown 29Ah running, the gain set 6993h (Vehicle Moving or RPM High) is used. Stock 01EDh at 620 rpm and below, 0159h at 750, 012Bh at 810, C9h at 1000, 48h at 1700 and above. Breakpoints: idle target crank period, word 25Ch (rpm = 1875000 / value); 7 points of (word x, word y).

## In the code

34D4..34EB: MOV X1,#6965h ; L A,25Ch ; CAL 58D3 ; JBR 21Ah.4 ; CMP A,0CAh ; JGE ; LB A,29Ah ; JEQ ; SUBB A,#1 ; MOV DP,#6993h with 29Ah counted down. P30 type: code-area curve 5D8Fh (2F74..2F82 there).

## In the emulator

With its values raised by a quarter: idle valve duty +1.0 points at idle neutral 2 (automatic drive).

The same table in the other firmware type: [[P30 Idle Feedback High Speed Error Threshold vs Idle Target|P30-Idle-Feedback-High-Speed-Error-Threshold-vs-Idle-Target]].

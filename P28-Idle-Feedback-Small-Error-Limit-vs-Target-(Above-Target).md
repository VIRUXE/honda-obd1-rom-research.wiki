**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6949` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: as stored) |
| Units | µs per rev (shown = stored x 32) |
| How sure | High |

The last entry, a period of 0, is the end mark of the list; TunerPro shows its speed as -2147483648. Values: crank period error word (units of 0CAh): limit between the small-error gains 6981h and the large-error gains 6987h. Stock 48h, 48h, 32h, 2Bh, 1Ch, 0Dh, 0Dh. Breakpoints: idle target crank period, word 25Ch (rpm = 1875000 / value); 7 points of (word x, word y).

## In the code

34C1..34C4: JBR 21Ah.4 ; MOV X1,#6949h selects it when the engine speed is above target; same use as 692Dh (CAL 58D3 at 34C9, CMP A,0CAh at 34CC). P30 type: code-area curve 5D68h.

## In the emulator

With its values raised by a quarter: injector time +248 % at cold lift off (cold drive); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Idle Feedback Small Error Limit vs Target (Above Target)|P30-Idle-Feedback-Small-Error-Limit-vs-Target-(Above-Target)]].

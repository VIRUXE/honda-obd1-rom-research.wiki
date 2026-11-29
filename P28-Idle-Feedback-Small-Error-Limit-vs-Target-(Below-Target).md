**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x692D` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 7 x 2 words |
| Units | per column: Idle target (RPM): RPM; Error limit (µs per rev): µs per rev |
| How sure | High |

Seven points of two words (read at 0x34C9 with the word-pair lookup at 0x58D3): the idle target as a crank period (rpm = 1875000 / word), falling from FFFFh, and the limit at that target. Values: crank period error word (same units as the speed error 0CAh): at or below it the small-error gains 6981h are used, above it the large-error gains 6987h. Stock 4Bh at 620 rpm and below, 33h at 750, 22h at 810, 1Ch at 1000, 0Ah at 1500 and above. Breakpoints: idle target crank period, word 25Ch (rpm = 1875000 / value); 7 points of (word x, word y). Values shown as stored.

## In the code

34BB..34D1: MOV DP,#6987h ; MOV X1,#692Dh (6949h when 21Ah.4 is set) ; L A,25Ch ; CAL 58D3 (word-pair lookup) ; CMP A,0CAh ; JLT ; MOV DP,#6981h. The P30 type does the same with a curve in its code area (5D4Ch). 21Ah.4 clear = engine speed below target (as for 6CFCh/6D0Ch at 0BE6). Placeholder shape is wrong: it is a curve.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Feedback Small Error Limit vs Target (Below Target)|P30-Idle-Feedback-Small-Error-Limit-vs-Target-(Below-Target)]].

**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6578` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | km/h (shown = stored) |
| How sure | High |

Values: road speed km/h; while the estimate is 4th gear, 4th is kept as long as road speed 0CCh is above this (89h at full throttle to 1Eh closed). Breakpoints: throttle position (0D1h), 9 points.

## In the code

Not in the P30 type (new block 38E3-39B5, D4 range 211h.7). 3902-3918: MOV X1,#tbl\_658a ; CMPB 2B1h,#4 ; JLT ; MOV X1,#tbl\_6578 ; LB A,0D1h ; CAL 5839 ; MOVB r6,#4 ; CMPB A,0CCh ; JLT 3952 takes 4th. r6 is stored as the estimated gear 2B1h (39B2) and, after the ratio check with 65E4h, as 2B2h, which the lock-up logic tests at 3A08. The gearbox shifts by itself; the ECU only follows it. Placeholder gave no input: it is throttle.

## In the emulator

With its values raised by a quarter: output lock-up high 71 to 76 % of the time at lift off (automatic drive). The code read this table only with the automatic gearbox, in test mode, with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear.

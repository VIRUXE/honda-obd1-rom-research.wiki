**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x65C0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | km/h (shown = stored) |
| How sure | High |

Values: road speed km/h; while the estimate is 2nd or higher, 2nd is kept as long as road speed 0CCh is above this (29h to 0Bh). Breakpoints: throttle position (0D1h), 9 points.

## In the code

3934-394C: MOV X1,#tbl\_65d2 ; CMPB 2B1h,#2 ; JLT ; MOV X1,#tbl\_65c0 ; LB A,0D1h ; CAL 5839 ; MOVB r6,#2 ; CMPB A,0CCh ; JLT 3952 takes 2nd, else r6 = 1 (394E). Not in the P30 type.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the automatic gearbox and the A/C on in gear.

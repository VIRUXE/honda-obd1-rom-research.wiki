**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x663C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | High |

Values: throttle sensor byte 0D1h below which lock-up is allowed again. Breakpoints: road speed km/h (0CCh), 12 points.

## In the code

Same table as the P30 type's 64D6 (hint confirmed). 37CA-37D8: LB A,0CCh ; MOV X1,#tbl\_663c ; CAL 5839 ; STB A,r2, the value compared with throttle r5 while 22Eh.7 is set (hysteresis partner of 6624h) ; MB 22Eh.7,C. Placeholder input is right.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start.

The same table in the other firmware type: [[P30 Lock-Up Re-Engage Throttle vs Road Speed (D4)|P30-Lock-Up-Re-Engage-Throttle-vs-Road-Speed-(D4)]].

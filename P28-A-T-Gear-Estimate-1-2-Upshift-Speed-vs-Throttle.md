**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x65D2` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | km/h (shown = stored) |
| How sure | High |

Values: road speed km/h above which the estimate goes to 2nd gear (3Ah at full throttle to 11h closed). Breakpoints: throttle position (0D1h), 9 points.

## In the code

3934-394C: used when the estimated gear 2B1h is below 2 ; LB A,0D1h ; CAL 5839 ; CMPB A,0CCh ; JLT 3952 with r6 = 2. Hysteresis partner of 65C0h. Not in the P30 type.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start.

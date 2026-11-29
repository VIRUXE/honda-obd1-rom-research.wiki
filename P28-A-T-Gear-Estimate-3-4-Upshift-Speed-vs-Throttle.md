**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x658A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | km/h (shown = stored) |
| How sure | High |

Values: road speed km/h above which the estimate goes to 4th gear (9Eh at full throttle to 33h closed). Breakpoints: throttle position (0D1h), 9 points.

## In the code

3902-3918: used when the estimated gear 2B1h is below 4 (JLT 390E keeps tbl\_658a) ; LB A,0D1h ; CAL 5839 ; CMPB A,0CCh ; JLT 3952 with r6 = 4. Higher than the 4-3 line 6578h, so the pair is a hysteresis. D4 range only (211h.7 set, 38FC). Not in the P30 type.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start.

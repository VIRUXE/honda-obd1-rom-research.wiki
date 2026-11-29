**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x659C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | km/h (shown = stored) |
| How sure | High |

Values: road speed km/h; while the estimate is 3rd or higher, 3rd is kept as long as road speed 0CCh is above this (61h to 1Eh). Breakpoints: throttle position (0D1h), 9 points.

## In the code

391A-3932: MOV X1,#tbl\_65ae ; CMPB 2B1h,#3 ; JLT ; MOV X1,#tbl\_659c ; LB A,0D1h ; CAL 5839 ; MOVB r6,#3 ; CMPB A,0CCh ; JLT 3952 takes 3rd. Entered from the D4 path when 4th fails and directly in the D3 range (211h.6, 38F9). Not in the P30 type.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear.

**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x656A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium, carried from the P30 type |

Values: throttle sensor counts (0B9h) subtracted from the lock-up throttle lines. Breakpoints: road speed km/h. Carried from the table at 0x6480 of the P30 type, whose code this was read from (the tables were paired by order, bytes 86%); the RAM addresses named are that ROM's.

## In the code

31DE..31E4 look it up with 0B4h into r4; 3200/3220 subtract it from the D3/D4 throttle lines before comparing with 0B9h to set 22Eh.4/22Eh.6, which reload hold timer 2CEh at 33BB..33C6 in the lock-up solenoid routine (P0.4 at 3387).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start.

The same table in the other firmware type: [[P30 Lock-Up Throttle Line Margin vs Road Speed|P30-Lock-Up-Throttle-Line-Margin-vs-Road-Speed]].

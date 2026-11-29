**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x6480` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium |

Values: throttle sensor counts (0B9h) subtracted from the lock-up throttle lines. Breakpoints: road speed km/h.

## In the code

31DE..31E4 look it up with 0B4h into r4; 3200/3220 subtract it from the D3/D4 throttle lines before comparing with 0B9h to set 22Eh.4/22Eh.6, which reload hold timer 2CEh at 33BB..33C6 in the lock-up solenoid routine (P0.4 at 3387).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Lock-Up Throttle Line Margin vs Road Speed|P28-Lock-Up-Throttle-Line-Margin-vs-Road-Speed]].

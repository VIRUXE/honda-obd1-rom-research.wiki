**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x64D6` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | High |

Values: throttle sensor byte 0B9h below which lock-up is allowed again. Breakpoints: road speed km/h.

## In the code

320C..3218: looked up with 0B4h, compared with 0B9h while 22Eh.7 is set (hysteresis partner of the D4 release line), clears 22Eh.7 used at 335C for P0.4.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Lock-Up Re-Engage Throttle vs Road Speed (D4)|P28-Lock-Up-Re-Engage-Throttle-vs-Road-Speed-(D4)]].

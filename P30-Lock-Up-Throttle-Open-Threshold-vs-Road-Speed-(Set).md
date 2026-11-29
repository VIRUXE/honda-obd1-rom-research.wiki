**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x64F8` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V above closed (shown = stored x 5 / 1024) |
| How sure | High |

Values: scaled throttle counts (0BCh) above the learned closed position [311h]. Breakpoints: road speed km/h. Values shown as stored.

## In the code

3263..326F: used while 22Eh.3 is clear (the higher, switch-on side of the hysteresis); value + [311h] compared with 0BCh sets 22Eh.3, tested at 3335.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Lock-Up Throttle Open Threshold vs Road Speed (Set)|P28-Lock-Up-Throttle-Open-Threshold-vs-Road-Speed-(Set)]].

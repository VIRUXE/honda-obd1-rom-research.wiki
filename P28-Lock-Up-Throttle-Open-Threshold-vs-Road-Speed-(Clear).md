**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6654` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V above closed (shown = stored x 5 / 1024) |
| How sure | High, carried from the P30 type |

Values: scaled throttle counts (0BCh) above the learned closed position [311h]. Breakpoints: road speed km/h. Carried from the table at 0x64EE of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Throttle sensor volts above the learned closed position (10-bit counts of 5 / 1024 V).

## In the code

325B..326F: used while 22Eh.3 is set; value + [311h] is compared with 0BCh and the result written to 22Eh.3 (throttle open), which selects the powered or coasting lock-up conditions at 3335 for P0.4.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start.

The same table in the other firmware type: [[P30 Lock-Up Throttle Open Threshold vs Road Speed (Clear)|P30-Lock-Up-Throttle-Open-Threshold-vs-Road-Speed-(Clear)]].

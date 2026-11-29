**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x64EE` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V above closed (shown = stored x 5 / 1024) |
| How sure | High |

Values: scaled throttle counts (0BCh) above the learned closed position [311h]. Breakpoints: road speed km/h. Values shown as stored. Throttle sensor volts above the learned closed position (10-bit counts of 5 / 1024 V).

## In the code

325B..326F: used while 22Eh.3 is set; value + [311h] is compared with 0BCh and the result written to 22Eh.3 (throttle open), which selects the powered or coasting lock-up conditions at 3335 for P0.4.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Lock-Up Throttle Open Threshold vs Road Speed (Clear)|P28-Lock-Up-Throttle-Open-Threshold-vs-Road-Speed-(Clear)]].

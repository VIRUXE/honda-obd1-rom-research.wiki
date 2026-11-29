**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6349` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High |

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h).

## In the code

Same use as 632D (17Ah, read at 1783); 3EF6 selects it when the automatic flag 216h.3 is set.

## In the emulator

With its values raised by a quarter: fuel cut stop 3370 resume 911 became stop 3370 resume 1075 rpm at lift off (automatic drive); number of injections 38 to 58 at lift off (automatic drive). The code read this table only with the automatic gearbox, with EGR switched on and its thresholds in the code opened, with the EGR test command forced, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Decel Fuel Cut Resume RPM vs Coolant Temp (Automatic)|P28-Decel-Fuel-Cut-Resume-RPM-vs-Coolant-Temp-(Automatic)]].

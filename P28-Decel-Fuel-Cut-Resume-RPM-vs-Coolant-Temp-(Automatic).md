**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x6469` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High, carried from the P30 type |

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x6349 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

Same use as 632D (17Ah, read at 1783); 3EF6 selects it when the automatic flag 216h.3 is set.

## In the emulator

With its values raised by a quarter: fuel cut stop 3370 resume 911 became stop 3370 resume 1075 rpm at lift off (automatic drive); number of injections 38 to 58 at lift off (automatic drive). The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start, with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

The same table in the other firmware type: [[P30 Decel Fuel Cut Resume RPM vs Coolant Temp (Automatic)|P30-Decel-Fuel-Cut-Resume-RPM-vs-Coolant-Temp-(Automatic)]].

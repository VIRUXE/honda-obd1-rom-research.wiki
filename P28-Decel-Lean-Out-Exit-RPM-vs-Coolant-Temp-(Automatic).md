**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x62B9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium, carried from the P30 type |

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x61AC of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

Same use as 6190 (1EAh, 18F5); 3F14 selects it when 216h.3 is set.

## In the emulator

With its values raised by a quarter: injector time +1 % at stop in gear (automatic drive). The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start, with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

The same table in the other firmware type: [[P30 Decel Lean-Out Exit RPM vs Coolant Temp (Automatic)|P30-Decel-Lean-Out-Exit-RPM-vs-Coolant-Temp-(Automatic)]].

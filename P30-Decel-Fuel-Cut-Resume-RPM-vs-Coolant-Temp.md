**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x632D` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High |

Values: low-cam rpm code (90h = 2500 rpm cold, 40h = 1000 rpm hot). Breakpoints: coolant temperature (0C1h).

## In the code

3EED/3EFC VCAL 0 on 0C1h, low byte of word 17Ah (5FB5); 1783 loads it when cut flag 11Ch.2 is set and 17BF compares it with rpm 12Dh. Manual gearbox: selected when 216h.3 is clear (3EF3).

## In the emulator

With its values raised by a quarter: injector time -4 % at coast 2 (second warm drive) and -3 % at cold lift off (cold drive) (and in 1 more leg); fuel cut stop 3880 resume 2519 became stop 3880 resume 3649 rpm at cold lift off (cold drive) and stop 4872 resume 905 became stop 4872 resume 1079 rpm at coast 2 (second warm drive) (and in 1 more leg); number of injections 4 to 12 at coast 2 (second warm drive) and 239 to 520 at cold lift off (cold drive) (and in 1 more leg).

The same table in the other firmware type: [[P28 Decel Fuel Cut Resume RPM vs Coolant Temp|P28-Decel-Fuel-Cut-Resume-RPM-vs-Coolant-Temp]].

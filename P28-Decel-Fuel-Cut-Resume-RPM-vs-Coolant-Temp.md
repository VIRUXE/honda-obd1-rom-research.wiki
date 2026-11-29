**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x644D` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High, carried from the P30 type |

Values: low-cam rpm code (90h = 2500 rpm cold, 40h = 1000 rpm hot). Breakpoints: coolant temperature (0C1h). Carried from the table at 0x632D of the P30 type, whose code this was read from (the tables were paired by order, bytes 93%); the RAM addresses named are that ROM's.

## In the code

3EED/3EFC VCAL 0 on 0C1h, low byte of word 17Ah (5FB5); 1783 loads it when cut flag 11Ch.2 is set and 17BF compares it with rpm 12Dh. Manual gearbox: selected when 216h.3 is clear (3EF3).

## In the emulator

With its values raised by a quarter: injector time -3 % at coast 2 (second warm drive) and -2 % at coast (second warm drive) (and in 1 more leg); fuel cut stop 3802 resume 2519 became stop 3802 resume 3649 rpm at cold lift off (cold drive) and stop 4872 resume 905 became stop 4872 resume 1079 rpm at coast 2 (second warm drive) (and in 1 more leg); number of injections 4 to 12 at coast 2 (second warm drive) and 264 to 538 at cold lift off (cold drive) (and in 1 more leg).

The same table in the other firmware type: [[P30 Decel Fuel Cut Resume RPM vs Coolant Temp|P30-Decel-Fuel-Cut-Resume-RPM-vs-Coolant-Temp]].

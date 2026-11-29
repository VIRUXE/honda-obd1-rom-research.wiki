**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x644D` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High, carried from the P30 type |

Values: low-cam rpm code (90h = 2500 rpm cold, 40h = 1000 rpm hot). Breakpoints: coolant temperature (0C1h). Carried from the table at 0x632D of the P30 type, whose code this was read from (the tables were paired by order, bytes 93%); the RAM addresses named are that ROM's.

## In the code

3EED/3EFC VCAL 0 on 0C1h, low byte of word 17Ah (5FB5); 1783 loads it when cut flag 11Ch.2 is set and 17BF compares it with rpm 12Dh. Manual gearbox: selected when 216h.3 is clear (3EF3).

The same table in the other firmware type: [[P30 Decel Fuel Cut Resume RPM vs Coolant Temp|P30-Decel-Fuel-Cut-Resume-RPM-vs-Coolant-Temp]].

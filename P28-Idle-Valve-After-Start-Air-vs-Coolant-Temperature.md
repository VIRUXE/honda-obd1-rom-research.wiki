**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6B7A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: word added to the idle valve command (same units as 25Ch, 3FFFh = full scale). Breakpoints: coolant temperature. Carried from the table at 0x68E6 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

30C2..30CA: while cranking/stalled (217h.5) VCAL 1 with 0C1h loads the word into 27Ch, which 3104 adds to the valve command sum 280h; after start it is decayed by the two step tables.

## In the emulator

With its values raised by a quarter: idle valve duty +1.9 points at cranking (cold drive) and +1.7 points at after start (cold drive) (and in 12 more legs).

The same table in the other firmware type: [[P30 Idle Valve After-Start Air vs Coolant Temperature|P30-Idle-Valve-After-Start-Air-vs-Coolant-Temperature]].

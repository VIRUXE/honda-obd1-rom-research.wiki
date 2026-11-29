**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x685F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x6679 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2E62 selects it when 216h.3 is clear (manual); same use as 6694h (27Ah at 2E68).

The same table in the other firmware type: [[P30 Idle Valve Opening While Cranking vs Coolant (Manual)|P30-Idle-Valve-Opening-While-Cranking-vs-Coolant-(Manual)]].

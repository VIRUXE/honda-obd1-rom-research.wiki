**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6829` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x6643 of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2B30 selects it when 216h.3 is clear (manual); same use as 665Eh: VCAL 1 with 0C1h at 2B38 stores 276h.

## In the emulator

With its values raised by a quarter: idle valve duty +1.0 points at tepid idle (cold drive) and +1.0 points at cold tip in (cold drive) (and in 4 more legs).

The same table in the other firmware type: [[P30 Idle Valve Base Opening vs Coolant Temp (Manual)|P30-Idle-Valve-Base-Opening-vs-Coolant-Temp-(Manual)]].

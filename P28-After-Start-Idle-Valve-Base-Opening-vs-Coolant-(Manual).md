**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6895` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium, carried from the P30 type |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x66AF of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2B33 selects it when 216h.3 is clear (manual); same use as 66CAh: VCAL 1 with 0C1h at 2B3F stores 278h, the base term while 21Ah.0 is clear.

## In the emulator

With its values raised by a quarter: idle valve duty +0.5 points at idle ac.

The same table in the other firmware type: [[P30 After-Start Idle Valve Base Opening vs Coolant (Manual)|P30-After-Start-Idle-Valve-Base-Opening-vs-Coolant-(Manual)]].

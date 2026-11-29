**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6643` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

## In the code

2B30 selects it when 216h.3 is clear (manual); same use as 665Eh: VCAL 1 with 0C1h at 2B38 stores 276h.

## In the emulator

With its values raised by a quarter: idle valve duty +1.0 points at tepid idle (cold drive) and +1.0 points at cold cruise (cold drive) (and in 4 more legs).

The same table in the other firmware type: [[P28 Idle Valve Base Opening vs Coolant Temp (Manual)|P28-Idle-Valve-Base-Opening-vs-Coolant-Temp-(Manual)]].

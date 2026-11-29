**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6679` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

## In the code

2E62 selects it when 216h.3 is clear (manual); same use as 6694h (27Ah at 2E68).

## In the emulator

With its values raised by a quarter: idle valve duty +3.6 points at cranking (cold drive) and +3.1 points at after start (cold drive) (and in 5 more legs).

The same table in the other firmware type: [[P28 Idle Valve Opening While Cranking vs Coolant (Manual)|P28-Idle-Valve-Opening-While-Cranking-vs-Coolant-(Manual)]].

**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6853` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh), before the speed factor 6862h. Breakpoints: intake air temperature.

## In the code

2CC3 selects it when 216h.3 is clear (manual); same use as 6844h. Stock bytes equal 6844h.

## In the emulator

With its values raised by a quarter: idle valve duty +0.6 points at idle ac.

The same table in the other firmware type: [[P28 Idle Valve A/C Addition vs Intake Air Temp (Manual)|P28-Idle-Valve-A-C-Addition-vs-Intake-Air-Temp-(Manual)]].

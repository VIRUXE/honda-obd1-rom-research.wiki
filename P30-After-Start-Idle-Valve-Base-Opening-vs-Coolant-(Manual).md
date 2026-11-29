**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x66AF` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

## In the code

2B33 selects it when 216h.3 is clear (manual); same use as 66CAh: VCAL 1 with 0C1h at 2B3F stores 278h, the base term while 21Ah.0 is clear.

## In the emulator

With its values raised by a quarter: idle valve duty +0.4 points at idle ac.

The same table in the other firmware type: [[P28 After-Start Idle Valve Base Opening vs Coolant (Manual)|P28-After-Start-Idle-Valve-Base-Opening-vs-Coolant-(Manual)]].

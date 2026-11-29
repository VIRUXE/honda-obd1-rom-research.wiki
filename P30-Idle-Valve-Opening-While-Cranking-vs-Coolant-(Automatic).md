**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6694` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

## In the code

2E56: while 217h.5 (cranking or stalled) is set; 2E5C when 216h.3 is set, VCAL 1 with 0C1h at 2E67 into 27Ah, plus 700h/500h from CAL 516b, stored as the command 25Eh (2EC1). 27Ah also seeds the feedback term after the start (2FAA).

## In the emulator

With its values raised by a quarter: idle valve duty +1.0 points at idle neutral (automatic drive) and +0.7 points at after start (automatic drive) (and in 1 more leg).

The same table in the other firmware type: [[P28 Idle Valve Opening While Cranking vs Coolant (Automatic)|P28-Idle-Valve-Opening-While-Cranking-vs-Coolant-(Automatic)]].

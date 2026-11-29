**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x687A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x6694 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

## In the code

2E56: while 217h.5 (cranking or stalled) is set; 2E5C when 216h.3 is set, VCAL 1 with 0C1h at 2E67 into 27Ah, plus 700h/500h from CAL 516b, stored as the command 25Eh (2EC1). 27Ah also seeds the feedback term after the start (2FAA).

## In the emulator

With its values raised by a quarter: idle valve duty +0.8 points at idle neutral (automatic drive) and +0.7 points at after start (automatic drive) (and in 1 more leg).

The same table in the other firmware type: [[P30 Idle Valve Opening While Cranking vs Coolant (Automatic)|P30-Idle-Valve-Opening-While-Cranking-vs-Coolant-(Automatic)]].

**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x67AE` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

## In the code

2C09: chosen when 258h is A08h or more (target 730 rpm or less) and 217h.6 is set; same use as 67C6h (2C25, 2C29).

## In the emulator

With its values raised by a quarter: idle valve duty +0.8 points at low battery and +0.7 points at stall test (automatic drive) (and in 11 more legs).

The same table in the other firmware type: [[P28 Alternator Load Speed Factor (ELD, Idle Target Low)|P28-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-Low)]].

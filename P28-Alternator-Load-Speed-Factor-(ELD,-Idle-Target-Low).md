**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A1A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High, carried from the P30 type |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x67AE of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2C09: chosen when 258h is A08h or more (target 730 rpm or less) and 217h.6 is set; same use as 67C6h (2C25, 2C29).

## In the emulator

With its values raised by a quarter: spark +0.5° at stall test (automatic drive); idle valve duty +0.8 points at low battery and +0.6 points at hot air (and in 11 more legs).

The same table in the other firmware type: [[P30 Alternator Load Speed Factor (ELD, Idle Target Low)|P30-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-Low)]].

**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A26` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High, carried from the P30 type |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x67BA of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

## In the code

2BFE: chosen when 258h is 964h..A07h (target 731..780 rpm) and 217h.6 is set; same use as 67C6h (2C25, 2C29). The placeholder input (coolant temperature) is wrong.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Alternator Load Speed Factor (ELD, Idle Target Mid)|P30-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-Mid)]].

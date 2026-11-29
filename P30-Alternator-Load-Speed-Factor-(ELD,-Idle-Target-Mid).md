**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x67BA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

## In the code

2BFE: chosen when 258h is 964h..A07h (target 731..780 rpm) and 217h.6 is set; same use as 67C6h (2C25, 2C29). The placeholder input (coolant temperature) is wrong.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Alternator Load Speed Factor (ELD, Idle Target Mid)|P28-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-Mid)]].

**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x67C6` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

## In the code

2BF3: chosen when the idle target period 258h is below 964h (target above 780 rpm) and 217h.6 (ELD in use, option 6015h; see 3CE5) is set; VCAL 0 with 236h at 2C25, MULB by 0C5h at 2C29, the product indexes 680Eh. The placeholder input (coolant temperature) is wrong.

## In the emulator

With its values raised by a quarter: idle valve duty +1.4 points at after start (cold drive) and +0.9 points at cold lift off (cold drive) (and in 21 more legs).

The same table in the other firmware type: [[P28 Alternator Load Speed Factor (ELD, Idle Target High)|P28-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-High)]].

**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A32` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High, carried from the P30 type |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x67C6 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

## In the code

2BF3: chosen when the idle target period 258h is below 964h (target above 780 rpm) and 217h.6 (ELD in use, option 6015h; see 3CE5) is set; VCAL 0 with 236h at 2C25, MULB by 0C5h at 2C29, the product indexes 680Eh. The placeholder input (coolant temperature) is wrong.

## In the emulator

With its values raised by a quarter: idle valve duty +1.4 points at after start (cold drive) and +0.9 points at cold idle (cold drive) (and in 20 more legs).

The same table in the other firmware type: [[P30 Alternator Load Speed Factor (ELD, Idle Target High)|P30-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-High)]].

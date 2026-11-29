**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x691F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium, carried from the P30 type |

Values: engine speed, low-cam rpm code (9Ah cold to 5Ah hot, about 2810 to 1400 rpm); threshold used while flag 21Ah.2 is clear. Breakpoints: coolant temperature. Carried from the table at 0x6739 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2BE4: X1 = X2 + 0Eh (second half of tbl\_672b), LB A,0C1h, VCAL 0 -&gt; high byte of 292h (2BEB-2BEE); 08FC: taken as the threshold when 21Ah.2 is clear, so it is the upper point of the hysteresis whose lower point is 672B. Selected with 672B when 21Ah.0 is clear (59BC).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Off-Idle Engine Speed vs Coolant, Upper (After Start)|P30-Off-Idle-Engine-Speed-vs-Coolant,-Upper-(After-Start)]].

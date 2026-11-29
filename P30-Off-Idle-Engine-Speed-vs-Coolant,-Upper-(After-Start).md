**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6739` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Values: engine speed, low-cam rpm code (9Ah cold to 5Ah hot, about 2810 to 1400 rpm); threshold used while flag 21Ah.2 is clear. Breakpoints: coolant temperature.

## In the code

2BE4: X1 = X2 + 0Eh (second half of tbl\_672b), LB A,0C1h, VCAL 0 -&gt; high byte of 292h (2BEB-2BEE); 08FC: taken as the threshold when 21Ah.2 is clear, so it is the upper point of the hysteresis whose lower point is 672B. Selected with 672B when 21Ah.0 is clear (59BC).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Off-Idle Engine Speed vs Coolant, Upper (After Start)|P28-Off-Idle-Engine-Speed-vs-Coolant,-Upper-(After-Start)]].

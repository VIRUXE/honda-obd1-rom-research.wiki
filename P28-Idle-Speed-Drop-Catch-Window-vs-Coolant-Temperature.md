**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x69F0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ms (shown = stored x 10.24) |
| How sure | Medium |

Values: 7 pairs (temperature byte, timer byte): reload of countdown 2C2h, timer ticks; stock FFh throughout. Breakpoints: coolant temperature (0D9h). Values shown as stored. Shown in milliseconds: the value reloads countdown 2C2h, which the 10.24 ms timer task counts down.

## In the code

Same table as the P30 type's 6792h, which the hint gave to 69FEh. 4584..458C: MOV X1,#69F0h ; LB A,0D9h ; CAL 5839 ; STB A,298h, next to the catch speed 69CDh (458E); 333F copies 298h to 2C2h whenever the catch is not active. Tick length not traced. Placeholder shape is wrong: it is a curve.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Speed Drop Catch Window vs Coolant Temperature|P30-Idle-Speed-Drop-Catch-Window-vs-Coolant-Temperature]].

**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6AB0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: 5 pairs (temperature byte, factor byte): factor / 128 multiplies the alternator load addition. Stock FFh (2.0) cold, C0h at A1h, 8Fh at 2Eh, 80h (1.0) from 28h. Breakpoints: coolant temperature (0D9h).

## In the code

459D..45A5: MOV X1,#6AB0h ; LB A,0D9h ; CAL 5839 ; STB A,[37Ah]. 3109..3117: after the triplet lookup of the alternator load addition (6A56h..6A9Eh via X2, VCAL 0), MOVB r1,[37Ah] ; MUL ; doubled high word = addition x factor / 128, which goes on to 268h. Placeholder input is right. No such table in the P30 type's data area.

## In the emulator

With its values raised by a quarter: spark +0.6° at stall test (automatic drive); idle valve duty +0.5 points at idle brake (second warm drive) and +0.5 points at idle (and in 4 more legs).

The same table in the other firmware type: [[P30 Idle Valve Alternator Load Addition Coolant Factor|P30-Idle-Valve-Alternator-Load-Addition-Coolant-Factor]].

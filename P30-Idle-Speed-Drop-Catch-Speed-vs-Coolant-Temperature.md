**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x676F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High |

Values: pairs (temperature byte, low-cam rpm code): speed the engine must fall through. Breakpoints: coolant temperature.

## In the code

2DDA/2DDF: VCAL 0 with 0C1h, compared with 236h at 2DE0 into 22Bh.6 (previous state in 22Bh.7); the catch at 2DF0 starts when the speed drops below it with 21Ah.0 set. Stock bytes equal 670Fh.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Speed Drop Catch Speed vs Coolant Temperature|P28-Idle-Speed-Drop-Catch-Speed-vs-Coolant-Temperature]].

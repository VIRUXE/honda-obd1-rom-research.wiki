**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6792` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ms (shown = stored x 10.24) |
| How sure | Medium |

Values: pairs (temperature byte, timer byte): reload of countdown 2E0h, timer ticks. Breakpoints: coolant temperature. Values shown as stored. Shown in milliseconds: the value is loaded into 2E0h (0x2DFB), which the 10.24 ms timer task counts down.

## In the code

2DCC/2DD1: VCAL 0 with 0C1h into 294h, copied to 2E0h at 2DFB whenever the catch is not active; the catch term 260h is kept only while 2E0h is not zero (2E25). The tick length of 2E0h was not traced.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Speed Drop Catch Window vs Coolant Temperature|P28-Idle-Speed-Drop-Catch-Window-vs-Coolant-Temperature]].

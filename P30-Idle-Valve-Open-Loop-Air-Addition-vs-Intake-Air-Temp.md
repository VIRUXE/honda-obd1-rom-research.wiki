**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x5DFC` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Hand-named, read from the code |

Idle valve opening added to the base opening by intake air temperature, while the idle valve runs without feedback (0x5DEF to 0x5DF9). Among the instructions (0x5DFC) in the ROM with number 230; the P28 type keeps it at 0x69A5 with the same bytes.

The same table in the other firmware type: [[P28 Idle Valve Open-Loop Air Addition vs Intake Air Temp|P28-Idle-Valve-Open-Loop-Air-Addition-vs-Intake-Air-Temp]].

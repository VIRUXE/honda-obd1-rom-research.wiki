**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6844` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh), before the speed factor 6862h. Breakpoints: intake air temperature.

## In the code

2CBA: only while 226h.4 is set (A/C switch 211h.2 on, set at 4309 beside the A/C clutch output P0.0); 2CBD when 216h.3 is set, VCAL 1 with 0C0h at 2CC8, times 6862h, plus the switch-on step [3D0h], stored in 266h and added to the command at 3107.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Valve A/C Addition vs Intake Air Temp (Automatic)|P28-Idle-Valve-A-C-Addition-vs-Intake-Air-Temp-(Automatic)]].

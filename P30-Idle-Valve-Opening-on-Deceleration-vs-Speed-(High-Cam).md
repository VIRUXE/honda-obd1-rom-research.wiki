**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x68B6` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 8 points of breakpoint byte + word (breakpoints: linear rpm code, RPM) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: triplets (rpm code, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh), 0 = no deceleration opening. Breakpoints: engine speed (linear rpm code 0AAh, 35.21 rpm per step).

## In the code

2E95..2EA7: with the high-speed flag 21Ah.2 set, 21Ch.4 set, coolant below 2Eh, road speed 5 km/h or more and 22Ah.1 set; used when 21Fh.1 (high cam) is set, VCAL 1 with 0AAh at 2EB4 into 274h, added to the learned value [30Ch] as command 25Eh. What sets 21Ch.4 was not traced.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Valve Opening on Deceleration vs Speed (High Cam)|P28-Idle-Valve-Opening-on-Deceleration-vs-Speed-(High-Cam)]].

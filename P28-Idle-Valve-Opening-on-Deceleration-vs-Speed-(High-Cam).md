**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6B4A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 8 points of breakpoint byte + word (breakpoints: linear rpm code, RPM) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: 8 triplets (rpm code, little-endian word): idle valve opening word (same units as the valve command, limited to 3FFFh), 0 = no deceleration opening. Stock 3FFFh from 55h up, 0A00h at 39h, 0 from 2Dh down. Breakpoints: engine speed (linear rpm code 0C2h, 35.21 rpm per step).

## In the code

Same table as the P30 type's 68B6h (hint confirmed). 33BD..33E4: with 21Ah.1 set, 26Eh zero, 21Ch.4 set, coolant below 2Eh, road speed 5 km/h or more and 22Ah.2 set; MOV X1,#6B4Ah ; LB A,0C2h, kept when 21Fh.1 (high cam) is set, else 6B62h with 238h; VCAL 0 into 272h, 228h.6 set, added to the learned value [30Ch] as 262h (33EF). What sets 21Ch.4 was not traced. Placeholder shape is wrong: it is a curve.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Valve Opening on Deceleration vs Speed (High Cam)|P30-Idle-Valve-Opening-on-Deceleration-vs-Speed-(High-Cam)]].

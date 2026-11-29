**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6B1D` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: triplets (rpm code, little-endian word): upper limit of the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x68A7 of the P30 type, whose code this was read from (the tables were paired by order, bytes 93%); the RAM addresses named are that ROM's.

## In the code

2D81/2D86: VCAL 1 with 236h into DP; 2DA6/2DC9 and 5D29 clamp the dashpot term 262h to it. 262h is added to the valve command at 3049 when idle feedback is off (228h.5 clear).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Dashpot Maximum Opening vs Engine Speed|P30-Dashpot-Maximum-Opening-vs-Engine-Speed]].

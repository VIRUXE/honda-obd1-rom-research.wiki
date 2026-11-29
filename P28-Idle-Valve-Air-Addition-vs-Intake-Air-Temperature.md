**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6BB0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: 6 triplets (temperature byte, little-endian word): word added to the idle valve command (all zero in this ROM). Breakpoints: intake air temperature (0D8h).

## In the code

Same table as the P30 type's 691Ch. 46D9..46DE and 7E2C..7E2D: LB A,0D8h ; MOV X1,#6BB0h ; VCAL 0 ; stored in 27Eh, the term the P30 type adds to the valve command sum; every value is 0000h so the effect cannot be observed. Placeholder shape is wrong: it is a curve by intake air temperature.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Valve Air Addition vs Intake Air Temperature|P30-Idle-Valve-Air-Addition-vs-Intake-Air-Temperature]].

**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x691C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: word added to the idle valve command (all zero in this ROM). Breakpoints: intake air temperature.

## In the code

30ED..30F3: VCAL 1 with 0C0h stores 27Eh, which 3101 adds to the valve command sum 280h; every value is 0000h so the effect cannot be observed.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Valve Air Addition vs Intake Air Temperature|P28-Idle-Valve-Air-Addition-vs-Intake-Air-Temperature]].

**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6932` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: valve-command word; (value - learned position 30Ch) x 2 x (baro factor - 80h) / 256 is added to the command. Breakpoints: coolant temperature.

## In the code

3173..318D: same computation as the automatic table, chosen when 216h.3 is clear; result 272h is added to command 25Ch at 31A0.

## In the emulator

With its values raised by a quarter: idle valve duty +0.7 points at cranking (cold drive) and +0.7 points at after start (cold drive) (and in 5 more legs).

The same table in the other firmware type: [[P28 Idle Valve Altitude Air Reference vs Coolant (Manual)|P28-Idle-Valve-Altitude-Air-Reference-vs-Coolant-(Manual)]].

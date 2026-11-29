**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6BC6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: valve-command word; (value - learned position 30Ch) x 2 x (baro factor - 80h) / 256 is added to the command. Breakpoints: coolant temperature. Carried from the table at 0x6932 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

3173..318D: same computation as the automatic table, chosen when 216h.3 is clear; result 272h is added to command 25Ch at 31A0.

## In the emulator

With its values raised by a quarter: injector time +248 % at cold lift off (cold drive); idle valve duty +0.7 points at cranking (cold drive) and +0.7 points at after start (cold drive) (and in 3 more legs); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Idle Valve Altitude Air Reference vs Coolant (Manual)|P30-Idle-Valve-Altitude-Air-Reference-vs-Coolant-(Manual)]].

**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6BE1` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: valve-command word; (value - learned position 30Ch) x 2 x (baro factor - 80h) / 256 is added to the command. Breakpoints: coolant temperature. Carried from the table at 0x694D of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

316D..318D: chosen when 216h.3 (automatic) is set; VCAL 1 with 0C1h, minus [30Ch], doubled, scaled by the low 7 bits of 290h into 272h, which 31A0 adds to command 25Ch. Reading as an altitude term rests on the 290h weighting (zero at sea level).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Valve Altitude Air Reference vs Coolant (Automatic)|P30-Idle-Valve-Altitude-Air-Reference-vs-Coolant-(Automatic)]].

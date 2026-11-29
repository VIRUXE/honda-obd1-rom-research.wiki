**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x68CB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | RPM (shown = 1875000 / stored) |
| How sure | Hand-named, read from the code |

The idle speed the engine computer aims for at each coolant temperature in normal running (0x2FD1 to 0x2FD7, 0x3076). From the code, it is used only while the engine is cold; warm, the target is one of the numbers inside the instructions from 0x2FDA (the first is 090Bh, 810 rpm), as in the P30 type.

## In the emulator

With its values raised by a quarter: spark -1.3° at tepid idle (cold drive); idle valve duty -6.6 points at tepid idle (cold drive) and -2.0 points at cool idle (cold drive).

The same table in the other firmware type: [[P30 Idle Speed vs Coolant Temperature|P30-Idle-Speed-vs-Coolant-Temperature]].

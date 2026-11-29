**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x66E5` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | RPM (shown = 1875000 / stored) |
| How sure | Hand-named, read from the code |

The idle speed the engine computer aims for at each coolant temperature in normal running. From the code, it is used only while the engine is cold; warm, the target is one of four numbers inside the instructions at 0x2B5C to 0x2BAB (810, 750, 700 and 665 rpm).

## In the emulator

With its values raised by a quarter: spark -1.3° at tepid idle (cold drive); idle valve duty -6.6 points at tepid idle (cold drive) and -2.0 points at cool idle (cold drive).

The same table in the other firmware type: [[P28 Idle Speed vs Coolant Temperature|P28-Idle-Speed-vs-Coolant-Temperature]].

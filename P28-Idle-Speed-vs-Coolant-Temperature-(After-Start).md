**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x68E0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | RPM (shown = 1875000 / stored) |
| How sure | Hand-named, read from the code |

The idle speed the engine computer aims for at each coolant temperature in the phase after starting, before flag 21Ah.0 is set (0x309D to 0x30A9, the flag set at 0x2F94 to 0x2FCE); road speed is one of the things that sets it. CROME calls this table idle speed while moving, which the code does not bear out.

## In the emulator

With its values raised by a quarter: spark +1.0° at after start (automatic drive) and +0.9° at after start (second warm drive) (and in 2 more legs); idle valve duty -4.2 points at cold idle (cold drive) and -2.4 points at after start (cold drive) (and in 4 more legs).

The same table in the other firmware type: [[P30 Idle Speed vs Coolant Temperature (After Start)|P30-Idle-Speed-vs-Coolant-Temperature-(After-Start)]].

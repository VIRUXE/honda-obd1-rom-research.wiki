**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x66FA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | RPM (shown = 1875000 / stored) |
| How sure | Hand-named, read from the code |

The idle speed the engine computer aims for at each coolant temperature in the phase after starting, before a flag (21Ah.0) is set; road speed is one of the things that sets it. CROME calls this table idle speed while moving, which the code does not bear out.

## In the emulator

With its values raised by a quarter: spark +0.9° at after start (second warm drive) and +0.9° at after start (automatic drive) (and in 1 more leg); idle valve duty -4.2 points at cold idle (cold drive) and -2.4 points at after start (cold drive) (and in 5 more legs).

The same table in the other firmware type: [[P28 Idle Speed vs Coolant Temperature (After Start)|P28-Idle-Speed-vs-Coolant-Temperature-(After-Start)]].

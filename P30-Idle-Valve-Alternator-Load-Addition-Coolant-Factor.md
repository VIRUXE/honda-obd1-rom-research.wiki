**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x5E3E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 128) |
| How sure | Hand-named, read from the code |

Multiplier by coolant temperature on the idle valve opening added for alternator load (0x5E23 to 0x5E35): 1.00 keeps it whole. Among the instructions (0x5E3E) in the ROM with number 230; the P28 type keeps it at 0x6AB0.

The same table in the other firmware type: [[P28 Idle Valve Alternator Load Addition Coolant Factor|P28-Idle-Valve-Alternator-Load-Addition-Coolant-Factor]].

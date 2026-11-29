**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x5B34` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | (shown = stored / 128) |
| How sure | Hand-named, read from the code |

Multiplier on the tip-in ignition retard by throttle position (0x5B18 to 0x5B25, multiplied with 237h): 1.00 keeps it whole, 0 removes it. Among the instructions (0x5B34) in the ROM with number 230; the P28 type keeps it at 0x6DA5.

The same table in the other firmware type: [[P28 Tip-In Ignition Retard Throttle Factor|P28-Tip-In-Ignition-Retard-Throttle-Factor]].

**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x5895` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

The same while flag 223h.4 is set (0x581B adds 2Ch to the table address). Among the instructions (0x5895) in the ROM with number 230.

**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x5B2E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 6 bytes |
| Units | as stored (firings) |
| How sure | Hand-named, read from the code |

Number of passes the tip-in ignition retard is held before it decays, by the gear index 24Fh (read at 0x5ADC). Among the instructions (0x5B2E) in the ROM with number 230; the P28 type keeps it at 0x6D9F. Loaded into 24Eh, which the engine calculation counts down at 0x0E12.

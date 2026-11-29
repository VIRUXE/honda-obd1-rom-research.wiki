**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x5869` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Ignition retard during torque reduction once the request is above the first threshold row (flag 0A0h.1 set, 0x5810 to 0x5822), in place of Torque Reduction Ignition Retard vs RPM. All FFh in the factory ROM. Among the instructions (0x5869) in the ROM with number 230; the P28 type keeps it at 0x675E.

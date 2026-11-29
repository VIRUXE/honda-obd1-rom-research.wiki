**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x584D` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 7 x 4 bytes |
| Units | V (shown = stored x 5 / 256) |
| How sure | Hand-named, read from the code |

Thresholds for the torque reduction request input 0BFh: the request level is 1 plus the number of rows whose threshold it exceeds (0x10D2 to 0x10E3 with the comparisons at 0x5828). The column depends on engine speed and manifold pressure flags. FFh throughout in the factory ROM, so the request never rises. Among the instructions (0x584D) in the ROM with number 230; the P28 type keeps this table at 0x66EA. Shown as the voltage of the torque reduction request input 0BFh (an A/D channel, top eight bits of 5 V).

The same table in the other firmware type: [[P28 Torque Reduction Request Level Thresholds|P28-Torque-Reduction-Request-Level-Thresholds]].

**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x5D68` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 7 x 2 words |
| Units | per column: Idle target (RPM): RPM; Error limit (µs per rev): µs per rev |
| How sure | Hand-named, read from the code |

The same while the engine speed is above the target (flag 21Ah.5, 0x2F63). Among the instructions (0x5D68) in the ROM with number 230; the P28 type keeps it at 0x6949.

The same table in the other firmware type: [[P28 Idle Feedback Small Error Limit vs Target (Above Target)|P28-Idle-Feedback-Small-Error-Limit-vs-Target-(Above-Target)]].

**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x5D8F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 7 x 2 words |
| Units | per column: Idle target (RPM): RPM; Error threshold (µs per rev): µs per rev |
| How sure | Hand-named, read from the code |

Seven points of two words (0x5D84 to 0x5D8C): the idle target as a crank period and the speed error above which the gain set for a moving car or high engine speed is used. Among the instructions (0x5D8F) in the ROM with number 230; the P28 type keeps it at 0x6965.

The same table in the other firmware type: [[P28 Idle Feedback High Speed Error Threshold vs Idle Target|P28-Idle-Feedback-High-Speed-Error-Threshold-vs-Idle-Target]].

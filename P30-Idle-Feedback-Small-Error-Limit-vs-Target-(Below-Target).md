**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x5D4C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: as stored) |
| Units | µs per rev (shown = stored x 32) |
| How sure | Hand-named, read from the code |

Seven points of two words (0x2F60 to 0x2F69, lookup at 0x4EFE): the idle target as a crank period (rpm = 1875000 / word), falling from FFFFh, and the speed error at or below which the small-error gains are used. Among the instructions (0x5D4C) in the ROM with number 230; the P28 type keeps it at 0x692D.

The same table in the other firmware type: [[P28 Idle Feedback Small Error Limit vs Target (Below Target)|P28-Idle-Feedback-Small-Error-Limit-vs-Target-(Below-Target)]].

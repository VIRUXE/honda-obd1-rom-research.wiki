**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6373` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | one word |
| Units | as stored |
| How sure | Hand-named, read from the code |

The first word of the entry: the value of the input word 0B6h above which the limit's crank period is raised (period = limit + (0B6h - this) x Ramp Slope / 65536, when warm and above the rpm gate 223h.2; 0x511D). 0B6h looks like the road-speed pulse period, which is not proven. Shown as stored.

## In the emulator

With every byte raised by 2: fuel cut stop 3880 resume 2519 became stop 3880 resume 2428 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Rev Limit Resume (Low Cam): Ramp Start|P28-Rev-Limit-Resume-(Low-Cam)-Ramp-Start]].

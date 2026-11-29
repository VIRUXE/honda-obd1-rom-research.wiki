**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x6499` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | one word |
| Units | as stored |
| How sure | Hand-named, read from the code |

The first word of the entry: the value of the input word 0B6h above which the limit's crank period is raised (period = limit + (0B6h - this) x Ramp Slope / 65536, when warm and above the rpm gate 223h.2; 0x511D). 0B6h looks like the road-speed pulse period, which is not proven. Shown as stored.

## In the emulator

With every byte raised by 2: injector time +390 % at lift off (automatic drive) and +223 % at cold lift off (cold drive) (and in 12 more legs); idle valve duty -3.7 points at coast 2 (second warm drive) and -3.7 points at lift off (and in 2 more legs); fuel cut stop 3802 resume 2519 became stop 3897 resume 2519 rpm at cold lift off (cold drive); 1 more kinds of output changed.

The same table in the other firmware type: [[P30 Rev Limit Cut (Low Cam): Ramp Start|P30-Rev-Limit-Cut-(Low-Cam)-Ramp-Start]].

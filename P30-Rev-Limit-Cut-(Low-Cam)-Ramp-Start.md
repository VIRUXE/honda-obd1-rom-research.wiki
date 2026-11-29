**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6379` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | one word |
| Units | as stored |
| How sure | Hand-named, read from the code |

The first word of the entry: the value of the input word 0B6h above which the limit's crank period is raised (period = limit + (0B6h - this) x Ramp Slope / 65536, when warm and above the rpm gate 223h.2; 0x511D). 0B6h looks like the road-speed pulse period, which is not proven. Shown as stored.

## In the emulator

With every byte raised by 2: injector time +403 % at lift off (automatic drive) and +219 % at cold lift off (cold drive) (and in 13 more legs); idle valve duty +4.5 points at cold lift off (cold drive) and -3.4 points at lift off (and in 3 more legs); number of injections 38 to 12 at lift off (automatic drive) and 174 to 85 at tip in (and in 14 more legs).

The same table in the other firmware type: [[P28 Rev Limit Cut (Low Cam): Ramp Start|P28-Rev-Limit-Cut-(Low-Cam)-Ramp-Start]].

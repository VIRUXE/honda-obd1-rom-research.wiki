**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6385` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | one word |
| Units | as stored |
| How sure | Hand-named, read from the code |

The first word of the entry: the value of the input word 0B6h above which the limit's crank period is raised (period = limit + (0B6h - this) x Ramp Slope / 65536, when warm and above the rpm gate 223h.2; 0x511D). 0B6h looks like the road-speed pulse period, which is not proven. Shown as stored.

## In the emulator

With every byte raised by 2: injector time -1 % at full throttle (second warm drive); idle valve duty -5.0 points at lift off and -0.7 points at coast 2 (second warm drive); number of injections 1533 to 995 at full throttle (second warm drive) and 1504 to 1023 at full throttle.

The same table in the other firmware type: [[P28 Rev Limit Cut (High Cam): Ramp Start|P28-Rev-Limit-Cut-(High-Cam)-Ramp-Start]].

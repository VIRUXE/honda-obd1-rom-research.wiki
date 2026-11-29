**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x64A5` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | one word |
| Units | as stored |
| How sure | Hand-named, read from the code |

The first word of the entry: the value of the input word 0B6h above which the limit's crank period is raised (period = limit + (0B6h - this) x Ramp Slope / 65536, when warm and above the rpm gate 223h.2; 0x511D). 0B6h looks like the road-speed pulse period, which is not proven. Shown as stored.

## In the emulator

With every byte raised by 2: idle valve duty -3.6 points at lift off and -1.9 points at coast 2 (second warm drive); number of injections 1537 to 1011 at full throttle (second warm drive) and 1504 to 1032 at full throttle.

The same table in the other firmware type: [[P30 Rev Limit Cut (High Cam): Ramp Start|P30-Rev-Limit-Cut-(High-Cam)-Ramp-Start]].

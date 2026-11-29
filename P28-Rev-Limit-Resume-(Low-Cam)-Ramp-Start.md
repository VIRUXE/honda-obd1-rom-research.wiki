**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x6493` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | one word |
| Units | as stored |
| How sure | Hand-named, read from the code |

The first word of the entry: the value of the input word 0B6h above which the limit's crank period is raised (period = limit + (0B6h - this) x Ramp Slope / 65536, when warm and above the rpm gate 223h.2; 0x511D). 0B6h looks like the road-speed pulse period, which is not proven. Shown as stored.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Rev Limit Resume (Low Cam): Ramp Start|P30-Rev-Limit-Resume-(Low-Cam)-Ramp-Start]].

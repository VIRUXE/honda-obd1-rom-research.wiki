**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x64A9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | one word |
| Units | as stored |
| How sure | Hand-named, read from the code |

The third word of the entry: how much the limit's crank period rises per unit of 0B6h above Ramp Start, / 65536 (0x511D). Shown as stored.

## In the emulator

With its values raised by a quarter: injector time +990 % at lift off (speed limiter set-up drive) and +959 % at full throttle (speed limiter set-up drive) (and in 6 more legs); spark +148.8° at tip in (speed limiter set-up drive) and +140.4° at cruise rich (speed limiter set-up drive) (and in 5 more legs); idle valve duty +2.8 points at lift off (speed limiter set-up drive); 2 more kinds of output changed. The code read this table only with the speed limiter switched on, its thresholds in the code opened and its gear rows set to 80h.

The same table in the other firmware type: [[P30 Rev Limit Cut (High Cam): Ramp Slope|P30-Rev-Limit-Cut-(High-Cam)-Ramp-Slope]].

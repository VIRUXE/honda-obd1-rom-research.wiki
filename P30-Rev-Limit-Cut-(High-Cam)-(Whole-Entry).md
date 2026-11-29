**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6385` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | 6 bytes |
| Units | as stored |
| How sure | High |

Values: 3 little-endian words as the low-cam entry: threshold on 0B6h, crank period (00FDh = 7411 rpm), slope. Values shown as stored.

## In the code

3F42 selects it instead of 6379 when 21Fh.1 is set; result in 180h. Wiki: 6387 High Cam Rev Limit Set; README binds 6387 as the rev limiter period.

## In the emulator

With every byte raised by 2: injector time -1 % at full throttle (second warm drive); idle valve duty -5.0 points at lift off and -0.7 points at coast 2 (second warm drive); number of injections 1533 to 995 at full throttle (second warm drive) and 1504 to 1023 at full throttle.

The same table in the other firmware type: [[P28 Rev Limit Cut (High Cam) (Whole Entry)|P28-Rev-Limit-Cut-(High-Cam)-(Whole-Entry)]].

**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x64A5` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | 4 bytes |
| Units | as stored |
| How sure | High, carried from the P30 type |

Values: 3 little-endian words as the low-cam entry: threshold on 0B6h, crank period (00FDh = 7411 rpm), slope. Carried from the table at 0x6385 of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

3F42 selects it instead of 6379 when 21Fh.1 is set; result in 180h. Wiki: 6387 High Cam Rev Limit Set; README binds 6387 as the rev limiter period.

## In the emulator

With every byte raised by 2: idle valve duty -3.6 points at lift off and -1.9 points at coast 2 (second warm drive); number of injections 1537 to 1011 at full throttle (second warm drive) and 1504 to 1032 at full throttle.

The same table in the other firmware type: [[P30 Rev Limit Cut (High Cam) (Whole Entry)|P30-Rev-Limit-Cut-(High-Cam)-(Whole-Entry)]].

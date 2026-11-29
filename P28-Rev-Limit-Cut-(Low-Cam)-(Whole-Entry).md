**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x6499` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | 6 bytes |
| Units | as stored |
| How sure | High, carried from the P30 type |

Values: 3 little-endian words: [0] threshold on 0B6h, [2] crank period, rpm = 1875000 / value (00FDh = 7411), [4] slope. Carried from the table at 0x6379 of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

3F39/3F4A loads word [2] of X2; 3F51..3F9F ramps 180h (wiki 'Actual Rev Cut') toward it, same 511D formula; compared with 0ACh at 181A. Low cam (21Fh.1 clear). Wiki: 637B Low Cam Rev Limit Set.

## In the emulator

With every byte raised by 2: injector time +390 % at lift off (automatic drive) and +223 % at cold lift off (cold drive) (and in 12 more legs); idle valve duty -3.7 points at coast 2 (second warm drive) and -3.7 points at lift off (and in 2 more legs); fuel cut stop 3802 resume 2519 became stop 3897 resume 2519 rpm at cold lift off (cold drive); 1 more kinds of output changed.

The same table in the other firmware type: [[P30 Rev Limit Cut (Low Cam) (Whole Entry)|P30-Rev-Limit-Cut-(Low-Cam)-(Whole-Entry)]].

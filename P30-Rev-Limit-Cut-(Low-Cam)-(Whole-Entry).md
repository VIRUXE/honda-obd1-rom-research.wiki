**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6379` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | 6 bytes |
| Units | as stored |
| How sure | High |

Values: 3 little-endian words: [0] threshold on 0B6h, [2] crank period, rpm = 1875000 / value (00FDh = 7411), [4] slope. Values shown as stored.

## In the code

3F39/3F4A loads word [2] of X2; 3F51..3F9F ramps 180h (wiki 'Actual Rev Cut') toward it, same 511D formula; compared with 0ACh at 181A. Low cam (21Fh.1 clear). Wiki: 637B Low Cam Rev Limit Set.

## In the emulator

With every byte raised by 2: injector time +403 % at lift off (automatic drive) and +219 % at cold lift off (cold drive) (and in 13 more legs); idle valve duty +4.5 points at cold lift off (cold drive) and -3.4 points at lift off (and in 3 more legs); number of injections 38 to 12 at lift off (automatic drive) and 174 to 85 at tip in (and in 14 more legs).

The same table in the other firmware type: [[P28 Rev Limit Cut (Low Cam) (Whole Entry)|P28-Rev-Limit-Cut-(Low-Cam)-(Whole-Entry)]].

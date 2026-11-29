**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x637F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | 6 bytes |
| Units | as stored |
| How sure | High |

Values: 3 little-endian words as the low-cam entry: threshold on 0B6h, crank period (0101h = 7296 rpm), slope. Values shown as stored.

## In the code

3F3F selects it instead of 6373 when 21Fh.1 (high-cam maps in use) is set; result in 182h. Wiki: 6381 High Cam Rev Limit Reset.

## In the emulator

With every byte raised by 2: idle valve duty -9.3 points at lift off and -6.1 points at coast 2 (second warm drive).

The same table in the other firmware type: [[P28 Rev Limit Resume (High Cam) (Whole Entry)|P28-Rev-Limit-Resume-(High-Cam)-(Whole-Entry)]].

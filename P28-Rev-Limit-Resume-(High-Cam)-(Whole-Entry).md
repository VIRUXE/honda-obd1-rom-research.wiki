**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x649F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | 6 bytes |
| Units | as stored |
| How sure | High, carried from the P30 type |

Values: 3 little-endian words as the low-cam entry: threshold on 0B6h, crank period (0101h = 7296 rpm), slope. Carried from the table at 0x637F of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

3F3F selects it instead of 6373 when 21Fh.1 (high-cam maps in use) is set; result in 182h. Wiki: 6381 High Cam Rev Limit Reset.

## In the emulator

With every byte raised by 2: idle valve duty -7.3 points at lift off and -3.8 points at coast 2 (second warm drive).

The same table in the other firmware type: [[P30 Rev Limit Resume (High Cam) (Whole Entry)|P30-Rev-Limit-Resume-(High-Cam)-(Whole-Entry)]].

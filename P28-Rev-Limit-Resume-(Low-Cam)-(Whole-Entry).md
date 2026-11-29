**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x6493` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | 6 bytes |
| Units | as stored |
| How sure | High, carried from the P30 type |

Values: 3 little-endian words: [0] threshold on word 0B6h (2B1Eh), [2] crank period, rpm = 1875000 / value (0101h = 7296), [4] slope raising the period per unit of 0B6h above [0]. Carried from the table at 0x6373 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

3F36/3F45 loads word [2]; 3F51..3FA2 ramps 182h (wiki 'Actual Rev Resume') toward it, through 511D (period = [2] + (0B6h - [0]) x [4] / 65536) when warm and above the rpm gate 223h.2; 181A compares with 0ACh. Low cam = 21Fh.1 clear (3F3C). Wiki: 6375 Low Cam Rev Limit Reset. 0B6h looks like the road-speed pulse period (not proven here).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Rev Limit Resume (Low Cam) (Whole Entry)|P30-Rev-Limit-Resume-(Low-Cam)-(Whole-Entry)]].

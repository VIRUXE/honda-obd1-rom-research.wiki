**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6373` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | 6 bytes |
| Units | as stored |
| How sure | High |

Values: 3 little-endian words: [0] threshold on word 0B6h (2B1Eh), [2] crank period, rpm = 1875000 / value (0101h = 7296), [4] slope raising the period per unit of 0B6h above [0]. Values shown as stored.

## In the code

3F36/3F45 loads word [2]; 3F51..3FA2 ramps 182h (wiki 'Actual Rev Resume') toward it, through 511D (period = [2] + (0B6h - [0]) x [4] / 65536) when warm and above the rpm gate 223h.2; 181A compares with 0ACh. Low cam = 21Fh.1 clear (3F3C). Wiki: 6375 Low Cam Rev Limit Reset. 0B6h looks like the road-speed pulse period (not proven here).

## In the emulator

With every byte raised by 2: fuel cut stop 3880 resume 2519 became stop 3880 resume 2428 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Rev Limit Resume (Low Cam) (Whole Entry)|P28-Rev-Limit-Resume-(Low-Cam)-(Whole-Entry)]].

**obd1-p28.xdf**, category [[P28 Closed Loop|P28-Closed-Loop]]. Address `0x60EB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, FF = on (stock), 00 = off; sets flag 219h.3 (copy 121h.3).

## In the code

Same table as the P30 type's 6005 (flag 219h.1 there, 219h.3 here). 5F5E: SLLB A, MB 219h.3,C, at the place of 6005 in the P30 routine (5581). 219h.3 clear gives specification code 40h at 5215-5217 (P30 48DF-48E1 with 219h.1), skips the closed-loop steps at 1B55/1BD1 and the block at 4A5C. The P30 name carries its own address (6005); here the byte is 60EBh.

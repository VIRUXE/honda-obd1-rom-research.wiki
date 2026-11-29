**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6FB2` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | 30 bytes |
| Units | as stored |
| How sure | High, carried from the P30 type |

Values: 30 bytes: phase 0..11 within one crank revolution for crank position count 0..23 (index = 12Ah, plus 6 when cylinder index 134h is odd); value = (index + 7) mod 12. Carried from the table at 0x6CEA of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

0555..0564: LB A,12Ah ; +6 if 134h.0 ; LCB A,tbl\_6cea[X1] ; CMPB A,133h ; JGE 0569 starts the injector pulse (3AEh/3B6h pulse words, CAL 4ce5). 133h is the start position computed at 2050..206D and 5C59 from pulse width 3ACh divided by tooth period 12Eh and the end position (6/7 or tbl\_601c). Firmware sequencing.

## In the emulator

With every byte raised by 2: injector time +248 % at cold lift off (cold drive) and +2 % at idle again (second warm drive) (and in 1 more leg); fuel cut stop 4872 resume 905 became stop 4872 rpm at coast 2 (second warm drive) and stop 3802 resume 2519 became stop 3893 resume 2523 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Injection Phase by Crank Position Counter|P30-Injection-Phase-by-Crank-Position-Counter]].

**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6F9A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 12 bytes |
| Units | as stored |
| How sure | Medium, carried from the P30 type |

Values: 24 AND-mask bytes, one per crank position count 0..23 (12Ah): FEh at counts 5 and 17 clears 120h.0, FDh at counts 11 and 23 clears 120h.1, FFh elsewhere. Carried from the table at 0x6CD2 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

Crank position interrupt 0503..050B: LB A,12Ah ; LCB A,tbl\_6cd2[X1] ; ANDB 120h,A. Bits 120h.0/.1 are set at 0621..0623 (SBR with cylinder index 134h AND 1) once an injection has been started and tested at 0550 (TBR) to skip a second one; that they mean 'injection done' is read from that use. Firmware sequencing, not a tuning value.

## In the emulator

With every byte raised by 2: injector time +2488 % at cold lift off (cold drive) and +2386 % at tepid idle (cold drive) (and in 42 more legs); spark +0.6° at stall test (automatic drive); fuel cut - became stop 2600 rpm at tip in and - became stop 1000 rpm at tepid idle (cold drive) (and in 42 more legs); 1 more kinds of output changed.

The same table in the other firmware type: [[P30 Injection Done Flag Reset Mask by Crank Position|P30-Injection-Done-Flag-Reset-Mask-by-Crank-Position]].

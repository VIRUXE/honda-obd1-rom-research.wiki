**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6CD2` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 2 x 12 bytes |
| Units | as stored |
| How sure | Medium |

Values: 24 AND-mask bytes, one per crank position count 0..23 (12Ah): FEh at counts 5 and 17 clears 120h.0, FDh at counts 11 and 23 clears 120h.1, FFh elsewhere. Values shown as stored.

## In the code

Crank position interrupt 0503..050B: LB A,12Ah ; LCB A,tbl\_6cd2[X1] ; ANDB 120h,A. Bits 120h.0/.1 are set at 0621..0623 (SBR with cylinder index 134h AND 1) once an injection has been started and tested at 0550 (TBR) to skip a second one; that they mean 'injection done' is read from that use. Firmware sequencing, not a tuning value.

## In the emulator

With every byte raised by 2: injector time +2305 % at cold lift off (cold drive) and +2281 % at tepid idle (cold drive) (and in 42 more legs); fuel cut - became stop 2600 rpm at tip in and - became stop 1000 rpm at tepid idle (cold drive) (and in 42 more legs); number of injections 174 to 0 at tip in and 200 to 0 at tepid idle (cold drive) (and in 41 more legs).

The same table in the other firmware type: [[P28 Injection Done Flag Reset Mask by Crank Position|P28-Injection-Done-Flag-Reset-Mask-by-Crank-Position]].

**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6FD0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 16 words |
| Units | as stored |
| How sure | Medium, carried from the P30 type |

Values: 16 words indexed by the injector output image 1BFh (low nibble): low byte = expected rotating mask 1B6h, high byte = expected 1BEh; 0000h/FFFFh = no check. Only the first 32 bytes are table, the rest up to 6FFFh is FFh fill. Carried from the table at 0x6D12 of the P30 type, whose code this was read from (the tables were paired by code 10); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

3AE1..3B05: 1B6h, 1BEh, 1BFh and cylinder counter 134h are read with interrupts off, the word at 6D12h + 2 x 1BFh is compared with 1BEh:1B6h and on a mismatch 3B07..3B38 switch the outputs off (ORB P2, #0Fh) and rebuild the sequence. Cylinder-sequencing plumbing; that the P2 low nibble drives the injectors was not traced here.

## In the emulator

With its values raised by a quarter: injector time -68 % at stall test (automatic drive) and -62 % at cold pull (cold drive) (and in 41 more legs); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Injector Output Sequence Check Table|P30-Injector-Output-Sequence-Check-Table]].

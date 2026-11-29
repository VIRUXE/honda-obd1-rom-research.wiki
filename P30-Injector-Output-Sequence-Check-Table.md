**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6D12` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 16 words |
| Units | as stored |
| How sure | Medium |

Values: 16 words indexed by the injector output image 1BFh (low nibble): low byte = expected rotating mask 1B6h, high byte = expected 1BEh; 0000h/FFFFh = no check. Only the first 32 bytes are table, the rest up to 6FFFh is FFh fill. Values shown as stored.

## In the code

3AE1..3B05: 1B6h, 1BEh, 1BFh and cylinder counter 134h are read with interrupts off, the word at 6D12h + 2 x 1BFh is compared with 1BEh:1B6h and on a mismatch 3B07..3B38 switch the outputs off (ORB P2, #0Fh) and rebuild the sequence. Cylinder-sequencing plumbing; that the P2 low nibble drives the injectors was not traced here.

## In the emulator

With its values raised by a quarter: injector time -92 % at coast 2 (second warm drive) and -60 % at cranking (cold drive) (and in 39 more legs).

The same table in the other firmware type: [[P28 Injector Output Sequence Check Table|P28-Injector-Output-Sequence-Check-Table]].

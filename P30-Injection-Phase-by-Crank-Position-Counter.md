**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6CEA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 5 x 6 bytes |
| Units | ° crank (shown = stored x 30) |
| How sure | High |

Indexed by the crank position count (0 to 23), plus 6 when the cylinder index is odd, so 30 entries: the row gives the first index, the column what to add. Shown in crank degrees: the stored phase 0 to 11 is a twelfth of a revolution, 30 degrees, each. Values: 30 bytes: phase 0..11 within one crank revolution for crank position count 0..23 (index = 12Ah, plus 6 when cylinder index 134h is odd); value = (index + 7) mod 12.

## In the code

0555..0564: LB A,12Ah ; +6 if 134h.0 ; LCB A,tbl\_6cea[X1] ; CMPB A,133h ; JGE 0569 starts the injector pulse (3AEh/3B6h pulse words, CAL 4ce5). 133h is the start position computed at 2050..206D and 5C59 from pulse width 3ACh divided by tooth period 12Eh and the end position (6/7 or tbl\_601c). Firmware sequencing.

## In the emulator

With every byte raised by 2: fuel cut stop 4872 resume 905 became stop 4872 rpm at coast 2 (second warm drive) and stop 3880 resume 2519 became stop 3798 resume 2523 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Injection Phase by Crank Position Counter|P28-Injection-Phase-by-Crank-Position-Counter]].

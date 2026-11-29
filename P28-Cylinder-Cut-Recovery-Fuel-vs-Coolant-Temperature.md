**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x67BC` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | ms (shown = stored x 0.0032) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 7 triplets (coolant byte, word); extra injection amount for a cylinder's first injection after it was cut, injector time units; all FFFFh in stock. Breakpoints: coolant temperature. Carried from the table at 0x65CC of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown in milliseconds on the scale of the injector pulse (3.2 us per count, as the dead time table).

## In the code

4592: LB A,0C1h, VCAL 1, result to 144h; 0590 (injection interrupt) loads 144h into the per-cylinder addition 3B6h[X1] when flag 11Dh.4 (cylinder-cut mode, set at 1137) is on and the cylinder's cut bit in 1CBh has just cleared. Not plain data: it is a (byte, word) curve. Sits right after the cut patterns tbl\_65c6.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Cylinder Cut Recovery Fuel vs Coolant Temperature|P30-Cylinder-Cut-Recovery-Fuel-vs-Coolant-Temperature]].

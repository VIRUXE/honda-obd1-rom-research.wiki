**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x65CC` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | ms (shown = stored x 0.0032) |
| How sure | Medium |

Values: 7 triplets (coolant byte, word); extra injection amount for a cylinder's first injection after it was cut, injector time units; all FFFFh in stock. Breakpoints: coolant temperature. Values shown as stored. Shown in milliseconds on the scale of the injector pulse (3.2 us per count, as the dead time table, which the emulator confirmed).

## In the code

4592: LB A,0C1h, VCAL 1, result to 144h; 0590 (injection interrupt) loads 144h into the per-cylinder addition 3B6h[X1] when flag 11Dh.4 (cylinder-cut mode, set at 1137) is on and the cylinder's cut bit in 1CBh has just cleared. Not plain data: it is a (byte, word) curve. Sits right after the cut patterns tbl\_65c6.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Cylinder Cut Recovery Fuel vs Coolant Temperature|P28-Cylinder-Cut-Recovery-Fuel-vs-Coolant-Temperature]].

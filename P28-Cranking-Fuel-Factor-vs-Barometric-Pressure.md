**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x643B` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | (shown = stored / 128) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: two-point curve (VCAL 2: baro high, factor, baro low, factor), factor = byte / 128. Stock: 80h at E3h and above, 5Ah at A7h and below. Breakpoints: barometric sample 0A4h. Carried from the table at 0x631B of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

13E2-13E8 looks it up with 0A4h while cranking and stores 152h; 13EA-13F2 multiplies it into the cranking pulse together with 153h and 138h.

## In the emulator

With its values raised by a quarter: injector time +24 % at cranking (cold drive) and +22 % at cranking (automatic drive) (and in 6 more legs).

The same table in the other firmware type: [[P30 Cranking Fuel Factor vs Barometric Pressure|P30-Cranking-Fuel-Factor-vs-Barometric-Pressure]].

**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x631B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: two-point curve (VCAL 2: baro high, factor, baro low, factor), factor = byte / 128. Stock: 80h at E3h and above, 5Ah at A7h and below. Breakpoints: barometric sample 0A4h.

## In the code

13E2-13E8 looks it up with 0A4h while cranking and stores 152h; 13EA-13F2 multiplies it into the cranking pulse together with 153h and 138h.

## In the emulator

With its values raised by a quarter: injector time +23 % at cranking (cold drive) and +22 % at cranking (second warm drive) (and in 6 more legs).

The same table in the other firmware type: [[P28 Cranking Fuel Factor vs Barometric Pressure|P28-Cranking-Fuel-Factor-vs-Barometric-Pressure]].

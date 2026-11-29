**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6317` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: two-point curve (VCAL 2: period high, factor, period low, factor), factor = byte / 128. Stock: 80h at 153 rpm and slower, 5Ah at 407 rpm and faster. Breakpoints: crank period high byte 0ADh (rpm = 1875000 / (256 x byte)).

## In the code

While cranking (117h.5) 13DA-13E0 looks it up with 0ADh and stores 153h; 13EA-13F2 multiplies it with the barometric factor 152h and the coolant cranking pulse 138h (table 62FF) to give the cranking injection pulse written at 1418-142E.

## In the emulator

With its values raised by a quarter: injector time +23 % at cranking (cold drive) and +22 % at cranking (second warm drive) (and in 6 more legs).

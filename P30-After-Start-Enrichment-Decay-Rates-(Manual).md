**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x608F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 4 words |
| Units | per firing (shown = stored / 2097152) |
| How sure | High |

Values: 4 little-endian words, each an 8.8 fixed-point amount subtracted per pass from the after-start factor 160h (2000h = 1.0): word 0 while above the first level 162h, word 1 while above the second level 164h, word 2 below that when intake air is cool (0C0h &gt;= 48h), word 3 below that when intake air is hot. Values shown as stored. Shown as the step taken off the after-start factor (160h, 2000h = 1.00) on each pass of the engine calculation, which runs once per firing; the word is 256 times finer than the factor, its low byte coming off the fraction byte 15Fh (0x1540 to 0x154C).

## In the code

1513 selects it when the automatic flag 116h.3 is clear; 1522-153F pick the word by 160h against 162h/164h and by IAT 0C0h; 1540-1552 subtract it from 160h:15Fh until 2000h, and 1575 stores the factor in 14Ah, multiplied into the pulse at 1D66. The start value comes from the coolant table 60A7 at 149F (eCtune PostfuelTable).

## In the emulator

With its values raised by a quarter: injector time -7 % at cold tip in (cold drive) and -6 % at cold cruise (cold drive) (and in 5 more legs).

The same table in the other firmware type: [[P28 After-Start Enrichment Decay Rates (Manual)|P28-After-Start-Enrichment-Decay-Rates-(Manual)]].

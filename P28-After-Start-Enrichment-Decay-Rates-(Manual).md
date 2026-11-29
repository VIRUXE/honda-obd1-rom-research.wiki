**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6187` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 4 words |
| Units | per firing (shown = stored / 2097152) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 4 little-endian words, each an 8.8 fixed-point amount subtracted per pass from the after-start factor 160h (2000h = 1.0): word 0 while above the first level 162h, word 1 while above the second level 164h, word 2 below that when intake air is cool (0C0h &gt;= 48h), word 3 below that when intake air is hot. Carried from the table at 0x608F of the P30 type, whose code this was read from (the tables were paired by code 4, order); the RAM addresses named are that ROM's. Values shown as stored. Shown as the step taken off the after-start factor (172h, 2000h = 1.00) on each pass of the engine calculation, once per firing; the word is 256 times finer than the factor, its low byte coming off the fraction byte 171h (0x1655 to 0x165A).

## In the code

1513 selects it when the automatic flag 116h.3 is clear; 1522-153F pick the word by 160h against 162h/164h and by IAT 0C0h; 1540-1552 subtract it from 160h:15Fh until 2000h, and 1575 stores the factor in 14Ah, multiplied into the pulse at 1D66. The start value comes from the coolant table 60A7 at 149F (eCtune PostfuelTable).

## In the emulator

With its values raised by a quarter: injector time -13 % at cold tip in (cold drive) and -6 % at cold cruise (cold drive) (and in 5 more legs).

The same table in the other firmware type: [[P30 After-Start Enrichment Decay Rates (Manual)|P30-After-Start-Enrichment-Decay-Rates-(Manual)]].

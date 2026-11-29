**obd1-p30.xdf**, category [[P30 Closed Loop|P30-Closed-Loop]]. Address `0x60D2` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 2 x 6 words |
| Units | % (shown = stored / 327.68) |
| How sure | High |

Values: 12 little-endian words, 6 for manual then 6 for automatic (116h.3): step added to (lean) or subtracted from (rich) the short-term correction 148h (8000h = 1.0) per update. Index 0: above about 3900 rpm; 1: rpm code 86h and above; 2: 40h and above; 3: below 40h; 4: idle; 5: correction at its limit (11Eh.4 clear).

## In the code

1B5A-1B6C and 781F-782E build the index, 1B7F selects this table when the sensor has not just switched, 1B93-1BA2 add the automatic offset and read the word, 1BF5/1BFF add or subtract it from er1, limited at 1C07-5F58 and stored in 148h at 1C68. With 116h.0 clear the code reads a second copy 1713h bytes higher (1B9D). The base ROM of eCtune has the same step logic at 1BC0-1C20.

## In the emulator

With its values raised by a quarter: injector time -6 % at hot air and -6 % at tip in (and in 12 more legs).

The same table in the other firmware type: [[P28 Closed Loop Integral Step|P28-Closed-Loop-Integral-Step]].

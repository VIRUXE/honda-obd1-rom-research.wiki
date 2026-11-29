**obd1-p28.xdf**, category [[P28 Closed Loop|P28-Closed-Loop]]. Address `0x61CF` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 6 words |
| Units | % (shown = stored / 327.68) |
| How sure | High |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 12 little-endian words, 6 for manual then 6 for automatic: step added to (lean) or subtracted from (rich) the short-term correction 148h (8000h = 1.0) per update. Index 0: above about 3900 rpm; 1: from about 2200 rpm; 2: from about 1000 rpm; 3: below; 4: idle; 5: correction at its limit. This set is used while flag 216h.0 is set; a second set of the same layout lies 30h bytes on (0x61FF), read while it is clear (0x1D3C to 0x1D5F: +0Ch for automatic with 11Eh.3, +30h with 11Eh.0 clear; 11Eh is a copy of 216h made at 0x0406). Name carried from the P30 type's table at 0x60D2 or 0x60EA; the layout and the two sets were read from this ROM's code.

## In the code

1B5A-1B6C and 781F-782E build the index, 1B7F selects this table when the sensor has not just switched, 1B93-1BA2 add the automatic offset and read the word, 1BF5/1BFF add or subtract it from er1, limited at 1C07-5F58 and stored in 148h at 1C68. With 116h.0 clear the code reads a second copy 1713h bytes higher (1B9D). The base ROM of eCtune has the same step logic at 1BC0-1C20.

## In the emulator

With its values raised by a quarter: injector time -4 % at tip in and +4 % at low battery (and in 11 more legs); spark +0.5° at stall test (automatic drive).

The same table in the other firmware type: [[P30 Closed Loop Integral Step|P30-Closed-Loop-Integral-Step]].

**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60F3` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium, carried from the P30 type |

Values: option byte, 00 = off (stock); non-zero makes 227h.3 follow variant flag 216h.0 and halves the scale of two data-block bytes. Carried from the table at 0x600C of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's.

## In the code

5655: with 6011 = 0, JEQ leaves 227h.3 = 0, otherwise MB C,216h.0 -&gt; 227h.3 (565E; uses of 227h.3 as for 6018). 57DA: the byte is also kept in r0 and at 57E6/57F4 decides whether the words 25Ch and 30Ch are shifted once more (when 0) before their high byte goes to 399h/39Ah.

The same table in the other firmware type: [[P30 Shift-Up Indicator by Variant Strap Enable|P30-Shift-Up-Indicator-by-Variant-Strap-Enable]].

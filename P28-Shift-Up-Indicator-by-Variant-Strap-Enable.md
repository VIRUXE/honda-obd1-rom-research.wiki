**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60F3` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium, carried from the P30 type |

Values: option byte, 00 = off (stock); non-zero makes 227h.3 follow variant flag 216h.0 and halves the scale of two data-block bytes. Carried from the table at 0x600C of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's.

## In the code

5655: with 6011 = 0, JEQ leaves 227h.3 = 0, otherwise MB C,216h.0 -&gt; 227h.3 (565E; uses of 227h.3 as for 6018). 57DA: the byte is also kept in r0 and at 57E6/57F4 decides whether the words 25Ch and 30Ch are shifted once more (when 0) before their high byte goes to 399h/39Ah.

## In the emulator

With the switch the other way: injector time +248 % at cold lift off (cold drive); output O2 heater off high 0 to 100 % of the time at tip in and 0 to 100 % of the time at tepid idle (cold drive) (and in 36 more legs); output interlock high 1 to 100 % of the time at stop in gear (automatic drive) and 100 to 31 % of the time at key on (second warm drive) (and in 3 more legs); 1 more kinds of output changed.

The same table in the other firmware type: [[P30 Shift-Up Indicator by Variant Strap Enable|P30-Shift-Up-Indicator-by-Variant-Strap-Enable]].

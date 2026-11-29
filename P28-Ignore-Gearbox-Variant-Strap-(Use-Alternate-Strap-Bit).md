**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60EA` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock); non-zero (with test mode 60FBh = 0) replaces the strap bytes read from 3C7h/3CFh by fixed values.

## In the code

Same table as the P30 type's 600F (hint confirmed). 5FA0 (from 7DF4, only when 60FBh = 0): non-zero puts bit 6 of strap byte 3C7h into 227h.5 and keeps only bit 7 of it (ANDB r1,#80h; the P30 type forces 80h); 5FB4: non-zero keeps bit 7 of 3CFh (automatic flag 216h.3) and forces bit 6 = 1, so 216h.0 and 216h.2 read 0 from the strap. New in this ROM: 6020 non-zero also clears PSWL.4 (ELD flag 217h.6 = 0) and makes 227h.4 the inverted bit 7 of 3C7h instead of option 60E9h; 5280 non-zero clears the 3C7h bit-6 flag in the reported option byte 3A8h.

## In the emulator

With the switch the other way: injector time +1 % at idle brake (second warm drive); spark +3.4° at idle in gear (automatic drive) and +1.9° at stop in gear (automatic drive) (and in 6 more legs); idle valve duty +3.7 points at idle in gear (automatic drive) and +2.2 points at stop in gear (automatic drive) (and in 23 more legs); 2 more kinds of output changed.

The same table in the other firmware type: [[P30 Ignore Gearbox Variant Strap (Use Alternate Strap Bit)|P30-Ignore-Gearbox-Variant-Strap-(Use-Alternate-Strap-Bit)]].

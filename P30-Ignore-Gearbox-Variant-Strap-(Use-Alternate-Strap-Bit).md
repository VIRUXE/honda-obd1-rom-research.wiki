**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x600F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock); non-zero (with 6011 = 0) replaces the strap bytes read from 3BFh/3C7h by fixed values.

## In the code

76D1: non-zero puts bit 6 of 3BFh into 227h.5 and forces r1 = 80h (so 217h.6 = 0, 216h.5 = 1 if 600B = 0, 227h.2 = 0); 76E6: non-zero keeps only bit 7 of 3C7h (automatic flag 216h.3) and forces bit 6 = 1, so 216h.0 and 216h.2 are 0. 76BD: non-zero also clears the 3BFh bit-6 flag reported in the option byte 398h. 227h.5 selects the rpm index of the high-cam ignition lookup (76A4).

## In the emulator

With the switch the other way: injector time +1 % at idle brake (second warm drive) and -1 % at coast 2 (second warm drive); spark +3.4° at idle in gear (automatic drive) and +1.9° at stop in gear (automatic drive) (and in 7 more legs); idle valve duty +3.8 points at idle in gear (automatic drive) and +2.4 points at stop in gear (automatic drive) (and in 23 more legs); 2 more kinds of output changed.

The same table in the other firmware type: [[P28 Ignore Gearbox Variant Strap (Use Alternate Strap Bit)|P28-Ignore-Gearbox-Variant-Strap-(Use-Alternate-Strap-Bit)]].

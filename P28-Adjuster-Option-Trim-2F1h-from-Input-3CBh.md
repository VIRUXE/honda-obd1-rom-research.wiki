**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60E5` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Bit 2: the trim 2F1h comes from input 3CBh (0x40D2). Off in the factory ROM.

## In the emulator

With every byte raised by 2: spark +29.8° at stop in gear (automatic drive) and +29.8° at idle again (second warm drive) (and in 38 more legs); dwell +5 % at cruise (second warm drive) and +3 % at full throttle (second warm drive) (and in 21 more legs).

The same table in the other firmware type: [[P30 Adjuster Option: Trim 2F1h from Input 3CBh|P30-Adjuster-Option-Trim-2F1h-from-Input-3CBh]].

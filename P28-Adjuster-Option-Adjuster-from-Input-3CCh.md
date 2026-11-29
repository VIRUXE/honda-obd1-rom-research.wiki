**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60E5` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Bit 0: with the test-mode option on, the adjuster 137h comes from input 3CCh (0x40BF). Off in the factory ROM.

## In the emulator

With every byte raised by 2: spark +29.8° at stop in gear (automatic drive) and +29.8° at idle again (second warm drive) (and in 38 more legs); dwell +5 % at cruise (second warm drive) and +3 % at full throttle (second warm drive) (and in 21 more legs).

The same table in the other firmware type: [[P30 Adjuster Option: Adjuster from Input 3CCh|P30-Adjuster-Option-Adjuster-from-Input-3CCh]].

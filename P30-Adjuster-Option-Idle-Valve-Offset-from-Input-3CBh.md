**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6000` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Bit 3: the idle valve offset 282h, added to the idle valve command at 0x31A3, comes from input 3CBh. Off in the factory ROM.

## In the emulator

With every byte raised by 2: spark +29.8° at stop in gear (automatic drive) and +29.8° at low battery (and in 38 more legs); dwell +5 % at cruise (second warm drive) and +3 % at full throttle (second warm drive) (and in 21 more legs).

The same table in the other firmware type: [[P28 Adjuster Option: Idle Valve Offset from Input 3CBh|P28-Adjuster-Option-Idle-Valve-Offset-from-Input-3CBh]].

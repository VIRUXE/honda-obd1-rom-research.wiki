**obd1-p30.xdf**, category [[P30 Switches|P30-Switches]]. Address `0x600B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked: the board strap that marks the variant with a road speed limiter (flag 216h.2, 0x55DF) is ignored, so there is no speed limiter in normal running, and the straps for the electrical load detector and the torque reduction input are read differently (0x562C, 0x48EC). The limiter itself works above about 4500 rpm on the Speed Limit value (0x7A3E, 0x1828). The name is the wiki's. The Speed Limit of the factory ROM is 255 km/h, which never cuts, so ticking this changes nothing there.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Speed Limiter Disabled|P28-Speed-Limiter-Disabled]].

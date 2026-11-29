**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x653A` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Low |

Values: fuel factor byte on the scale of the other coolant corrections (40h = 1.0); stock all FFh. Breakpoints: coolant temperature (0C1h).

## In the code

7 (breakpoint, value) pairs, not plain data: 4003..4008 VCAL 0 on 0C1h, stored in 15Eh; 5BBA..5BC2 puts it in the coolant fuel factor 153h in place of the 6034..605E curves when 11Dh.4 is set. 11Dh.4 is set at 1137 next to the mask table tbl\_65c6 (00,00,11,55,77,FF); calling that a cylinder-cut mode is my reading, the mode itself is not identified.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Coolant Fuel Correction (Cylinder Cut Mode)|P28-Coolant-Fuel-Correction-(Cylinder-Cut-Mode)]].

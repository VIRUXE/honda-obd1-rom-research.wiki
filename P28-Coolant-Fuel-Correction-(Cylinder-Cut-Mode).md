**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x66CE` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Medium |

Values: fuel factor byte on the scale of the other coolant corrections (40h = 1.0); 7 pairs; stock all FFh. Breakpoints: coolant temperature (0D9h).

## In the code

Same table as the P30 type's 653Ah. 4670..4677: LB A,r2 (0D9h) ; MOV X1,#66CEh ; CAL 5839 ; stored in 16Eh, between the lookups of 6148h and 6156h; 1E6C..1E6E use 16Eh as the coolant fuel factor only when 125h.4 is set (torque reduction active, set at 11FB next to the cylinder mask table 67B6h). Placeholder shape is wrong: it is a curve by coolant temperature.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Coolant Fuel Correction (Cylinder Cut Mode)|P30-Coolant-Fuel-Correction-(Cylinder-Cut-Mode)]].

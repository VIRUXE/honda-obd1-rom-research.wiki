**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x62C7` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 4 bytes |
| Units | (shown = stored / 128) |
| How sure | Hand-named, read from the code |

Fuel multiplier for each injector: the injector time is multiplied by byte / 128 (0x2280), so 1.000 changes nothing and more is richer. Used only while the switch Individual Cylinder Fuel Trim Enable (60F8) is on; the factory ROM has it off. CROME shows these bytes the other way round (2 - byte / 128), which the code does not bear out.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Individual Cylinder Fuel Trim|P30-Individual-Cylinder-Fuel-Trim]].

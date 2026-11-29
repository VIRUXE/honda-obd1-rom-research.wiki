**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x61BA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 4 bytes |
| Units | (shown = stored / 128) |
| How sure | Hand-named, read from the code |

Fuel multiplier for each injector: the injector time is multiplied by byte / 128 (0x1FC9), so 1.000 changes nothing and more is richer. CROME shows these bytes the other way round (2 - byte / 128), which the code does not bear out.

## In the emulator

With its values raised by a quarter: injector time +23 % at load and +23 % at tip in (and in 25 more legs).

The same table in the other firmware type: [[P28 Individual Cylinder Fuel Trim|P28-Individual-Cylinder-Fuel-Trim]].

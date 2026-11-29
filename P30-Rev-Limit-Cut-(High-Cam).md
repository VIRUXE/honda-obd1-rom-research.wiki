**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6387` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | one word |
| Units | RPM (shown = 1875000 / stored) |
| How sure | Hand-named, read from the code |

Fuel is cut above this engine speed while VTEC is on. The engine is on the high cam at the limiter, so this is the one that matters at full power.

## In the emulator

With its values raised by a quarter: number of injections 1533 to 1174 at full throttle (second warm drive) and 1504 to 1185 at full throttle.

The same table in the other firmware type: [[P28 Rev Limit Cut (High Cam)|P28-Rev-Limit-Cut-(High-Cam)]].

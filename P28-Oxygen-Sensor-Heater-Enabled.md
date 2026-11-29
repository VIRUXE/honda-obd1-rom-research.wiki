**obd1-p28.xdf**, category [[P28 Switches|P28-Switches]]. Address `0x60E8` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked: the engine computer drives and checks the oxygen sensor heater (flag 216h.6, set at 0x7B83 to 0x7B94 as in the P30 type). While the byte at 60F3 is not zero, the flag follows the inverse of the strap flag 216h.0 instead and this switch does nothing.

## In the emulator

With the switch the other way: output O2 heater off high 0 to 100 % of the time at tip in and 0 to 100 % of the time at tepid idle (cold drive) (and in 36 more legs).

The same table in the other firmware type: [[P30 Oxygen Sensor Heater Enabled|P30-Oxygen-Sensor-Heater-Enabled]].

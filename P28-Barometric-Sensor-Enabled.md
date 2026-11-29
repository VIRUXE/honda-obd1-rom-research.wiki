**obd1-p28.xdf**, category [[P28 Switches|P28-Switches]]. Address `0x60E9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked: the engine computer uses its barometric pressure sensor (flag 227h.4, set at 0x6026 to 0x6034 as in the P30 type). With the byte at 60EA not zero and debug mode off, a strap input decides instead.

## In the emulator

With the switch the other way: injector time +239 % at cold lift off (cold drive) and +8 % at cranking (cold drive) (and in 42 more legs); spark +1.6° at stall test (automatic drive); idle valve duty -2.6 points at cranking (cold drive) and -2.6 points at after start (cold drive) (and in 10 more legs); 1 more kinds of output changed.

The same table in the other firmware type: [[P30 Barometric Sensor Enabled|P30-Barometric-Sensor-Enabled]].

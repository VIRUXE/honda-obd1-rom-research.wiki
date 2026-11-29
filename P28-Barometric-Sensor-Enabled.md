**obd1-p28.xdf**, category [[P28 Switches|P28-Switches]]. Address `0x60E9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked: the engine computer uses its barometric pressure sensor (flag 227h.4, set at 0x6026 to 0x6034 as in the P30 type). With the byte at 60EA not zero and debug mode off, a strap input decides instead.

The same table in the other firmware type: [[P30 Barometric Sensor Enabled|P30-Barometric-Sensor-Enabled]].

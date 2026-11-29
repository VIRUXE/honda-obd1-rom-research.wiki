**obd1-p28.xdf**, category [[P28 Switches|P28-Switches]]. Address `0x60E7` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked: the engine computer uses a knock sensor. Off in ROMs for engines without one.

## In the emulator

With the switch the other way: injector time -5 % at cold pull (cold drive) and -2 % at cold lift off (cold drive); output MIL high 0 to 100 % of the time at tip in and 0 to 100 % of the time at tepid idle (cold drive) (and in 24 more legs).

The same table in the other firmware type: [[P30 Knock Sensor Enabled|P30-Knock-Sensor-Enabled]].

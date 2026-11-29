**obd1-p30.xdf**, category [[P30 Switches|P30-Switches]]. Address `0x6002` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked: the engine computer uses a knock sensor. Off in ROMs for engines without one.

## In the emulator

With the switch the other way: injector time -12 % at cool idle (cold drive) and -10 % at cold lift off (cold drive) (and in 2 more legs); output MIL high 0 to 100 % of the time at tip in and 0 to 100 % of the time at tepid idle (cold drive) (and in 24 more legs).

The same table in the other firmware type: [[P28 Knock Sensor Enabled|P28-Knock-Sensor-Enabled]].

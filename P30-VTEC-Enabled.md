**obd1-p30.xdf**, category [[P30 Switches|P30-Switches]]. Address `0x6001` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked: the engine computer uses VTEC.

## In the emulator

With the switch the other way: injector time -2 % at lift off and -2 % at coast 2 (second warm drive) (and in 2 more legs); output VTEC series high 100 to 0 % of the time at tip in and 100 to 0 % of the time at tepid idle (cold drive) (and in 43 more legs); output VTEC solenoid high 27 to 0 % of the time at lift off and 62 to 0 % of the time at full throttle (second warm drive) (and in 2 more legs).

The same table in the other firmware type: [[P28 VTEC Enabled|P28-VTEC-Enabled]].

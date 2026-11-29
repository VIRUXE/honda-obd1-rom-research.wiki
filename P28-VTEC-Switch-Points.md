**obd1-p28.xdf**, category [[P28 VTEC|P28-VTEC]]. Address `0x6542` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 4 bytes |
| Units | RPM (low-cam rpm code) |
| How sure | Hand-named, read from the code |

Engine speeds at which VTEC switches. Under load: VTEC comes on above On when the manifold pressure is over the VTEC Load Threshold. At any load: VTEC comes on above On whatever the load. It always goes off below the lowest Off. The ROM keeps two copies and a strap on the board chooses one, so change both rows.

## In the emulator

With its values raised by a quarter: injector time -2 % at coast 2 (second warm drive) and -2 % at lift off (and in 2 more legs); output VTEC solenoid high 27 to 0 % of the time at lift off and 62 to 0 % of the time at full throttle (second warm drive) (and in 2 more legs).

The same table in the other firmware type: [[P30 VTEC Switch Points|P30-VTEC-Switch-Points]].

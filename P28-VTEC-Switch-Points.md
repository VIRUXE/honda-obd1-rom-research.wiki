**obd1-p28.xdf**, category [[P28 VTEC|P28-VTEC]]. Address `0x6542` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 4 bytes |
| Units | RPM (low-cam rpm code) |
| How sure | Hand-named, read from the code |

Engine speeds at which VTEC switches. Under load: VTEC comes on above On when the manifold pressure is over the VTEC Load Threshold. At any load: VTEC comes on above On whatever the load. It always goes off below the lowest Off. The ROM keeps two copies and a strap on the board chooses one, so change both rows.

The same table in the other firmware type: [[P30 VTEC Switch Points|P30-VTEC-Switch-Points]].

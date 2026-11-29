**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6C7A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 8 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) |
| Units | ° crank (shown = stored x 45 / 64) |
| How sure | High, carried from the P30 type |

Values: dwell angle factor, unknown units: 10h up to 387 rpm rising to B8h at 8976 rpm; multiplied by the battery voltage factor 24Bh (from 69F6h, 3EE2) to give the dwell angle 24Ch/24Dh. Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 8 points. Carried from the table at 0x69E6 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown as crank degrees of coil charge with the battery factor at 1.00: the dwell angle is this value x the battery factor. Measured in the emulator from 800 to 3500 rpm, the coil charged for table x battery factor x 45/4096 degrees to within 0.4% (the battery factor is 40h, 1.00, at 14 V); at 5400 rpm it came out 7% shorter.

## In the code

0E87..0EB0: LB A,0AAh ; MOV X1,#tbl\_69e6 ; VCAL 0 ; STB A,24Ah ; MULB with 24Bh ; CAL 532d ; ST A,24Ch (and half of it to 24Dh), which CAL 4e2f at 0FB9/0FD9/0FF9 turns into the coil-on timer values next to the spark angle. eCtune names the same table DwellRpm2Table (6A56h, read at 0DC4 of base273) and the battery one DwellBatteryTable. Placeholder input is right.

## In the emulator

With its values raised by a quarter: spark +1.1° at stall test (automatic drive); dwell +27 % at idle in gear (automatic drive) and +27 % at stop in gear (automatic drive) (and in 39 more legs).

The same table in the other firmware type: [[P30 Ignition Dwell vs RPM|P30-Ignition-Dwell-vs-RPM]].

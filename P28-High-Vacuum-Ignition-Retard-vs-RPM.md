**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6DB1` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Medium, carried from the P30 type |

Values: ignition retard, byte / 4 deg: 0 up to 2500 rpm, 0Dh at 2750..2906, 11h (4.25 deg) at 3000..3406, 0 from 3719 rpm. Breakpoints: engine speed, low-cam rpm code 236h, 9 points. Carried from the table at 0x6AF5 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

0D7B..0D9A: when manifold vacuum 0A6h (barometric minus MAP) is at or above 49h/51h (222h.3), coolant 0C1h &lt; 2Eh and 21Dh.5 clear: LB A,236h ; MOV X1,#tbl\_6af5 ; VCAL 0 ; STB A,23Dh, a retard term summed at 0EE9. Why Honda retards in this band at light load is not shown. Placeholder input is right.

## In the emulator

With its values raised by a quarter: spark -0.9° at cruise 100 (automatic drive) and -0.6° at lift off (automatic drive) (and in 23 more legs).

The same table in the other firmware type: [[P30 High Vacuum Ignition Retard vs RPM|P30-High-Vacuum-Ignition-Retard-vs-RPM]].

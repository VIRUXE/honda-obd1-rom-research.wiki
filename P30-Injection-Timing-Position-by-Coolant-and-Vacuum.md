**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x601C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 2 x 3 bytes |
| Units | ° crank (shown = stored x 30) |
| How sure | Medium |

Values: 6 bytes: crank position count (0..11, the units of position table 6CEA) at which injection is timed to end. Bytes 0-2 for cold coolant (0C1h &gt;= AEh), 3-5 warmer; within each: high manifold vacuum, medium, low (0A6h against 70h/77h and 30h/38h). Values shown as stored. Shown in crank degrees: the crank position count runs 0 to 23 over two revolutions, 30 degrees a count.

## In the code

200D-2039 build the index from coolant 0C1h and vacuum 0A6h; 203A reads the byte into r6; 2050-2069 divide the pulse width (3ACh x 5/4) by the crank interval 12Eh and 5C59 subtracts that from the table value to get the injection start position 133h, which the injection interrupt compares with tbl\_6CEA at 055E-0562. That the value is the end of injection is inferred from that subtraction.

## In the emulator

With its values raised by a quarter: injector time +231 % at cold lift off (cold drive) and +11 % at cool idle (cold drive) (and in 1 more leg); fuel cut - became stop 1300 resume 1300 rpm at cool idle (cold drive) and stop 3880 resume 2519 became stop 3880 resume 2519 stop 1595 rpm at cold lift off (cold drive); number of injections 239 to 143 at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Injection Timing Position by Coolant and Vacuum|P28-Injection-Timing-Position-by-Coolant-and-Vacuum]].

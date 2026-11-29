**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6106` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 3 bytes |
| Units | ° crank (shown = stored x 30) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 6 bytes: crank position count (0..11, the units of position table 6CEA) at which injection is timed to end. Bytes 0-2 for cold coolant (0C1h &gt;= AEh), 3-5 warmer; within each: high manifold vacuum, medium, low (0A6h against 70h/77h and 30h/38h). Carried from the table at 0x601C of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's. Values shown as stored. Shown in crank degrees: the crank position count runs 0 to 23 over two revolutions, 30 degrees a count.

## In the code

200D-2039 build the index from coolant 0C1h and vacuum 0A6h; 203A reads the byte into r6; 2050-2069 divide the pulse width (3ACh x 5/4) by the crank interval 12Eh and 5C59 subtracts that from the table value to get the injection start position 133h, which the injection interrupt compares with tbl\_6CEA at 055E-0562. That the value is the end of injection is inferred from that subtraction.

The same table in the other firmware type: [[P30 Injection Timing Position by Coolant and Vacuum|P30-Injection-Timing-Position-by-Coolant-and-Vacuum]].

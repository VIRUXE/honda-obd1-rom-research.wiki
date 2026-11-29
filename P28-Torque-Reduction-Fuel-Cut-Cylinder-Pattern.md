**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x67B6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 6 bytes |
| Units | as stored |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 6 bytes, one per request level 2..7 (index = level - 2). Each byte is a mask over 8 consecutive injection events, bit set = that injection is skipped: 00h, 00h, 11h (1 in 4), 55h (1 in 2), 77h (3 in 4), FFh (all). Carried from the table at 0x65C6 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

114D indexes it with r1-2 (request level from analog input ADCR5 in 0BFh and pin P4.6, 107C-1134) and stores the byte in 1CBh; the injection interrupt tests bit 1CCh of 1CBh at 05A2 and skips the injection at 0585. The whole block needs 116h.5, which is clear in stock (option bytes 600B/6016, 5624-5634). That the requester is a traction-control type unit is inferred, not shown.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Torque Reduction Fuel Cut Cylinder Pattern|P30-Torque-Reduction-Fuel-Cut-Cylinder-Pattern]].

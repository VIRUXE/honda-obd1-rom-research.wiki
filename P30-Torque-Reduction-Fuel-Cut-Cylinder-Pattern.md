**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x65C6` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 6 bytes |
| Units | as stored |
| How sure | Medium |

Values: 6 bytes, one per request level 2..7 (index = level - 2). Each byte is a mask over 8 consecutive injection events, bit set = that injection is skipped: 00h, 00h, 11h (1 in 4), 55h (1 in 2), 77h (3 in 4), FFh (all). Values shown as stored.

## In the code

114D indexes it with r1-2 (request level from analog input ADCR5 in 0BFh and pin P4.6, 107C-1134) and stores the byte in 1CBh; the injection interrupt tests bit 1CCh of 1CBh at 05A2 and skips the injection at 0585. The whole block needs 116h.5, which is clear in stock (option bytes 600B/6016, 5624-5634). That the requester is a traction-control type unit is inferred, not shown.

## In the emulator

With its values raised by a quarter: injector time +91 % at cruise rich (torque reduction level-2 set-up drive) and +91 % at cruise lean (torque reduction level-2 set-up drive) (and in 4 more legs); dwell -10 % at full throttle (torque reduction level-2 set-up drive) and -9 % at cruise lean (torque reduction level-2 set-up drive) (and in 4 more legs). The code read this table only with torque reduction requested at level 2.

The same table in the other firmware type: [[P28 Torque Reduction Fuel Cut Cylinder Pattern|P28-Torque-Reduction-Fuel-Cut-Cylinder-Pattern]].

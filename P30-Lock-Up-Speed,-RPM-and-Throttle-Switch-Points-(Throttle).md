**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x647E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 2 bytes |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium |

Values: 19 pairs (clear threshold, set threshold): pairs 0-7 road speed km/h for flags 22Ch.0-7, pairs 8-15 road speed for 22Dh.0-7, pair 16 road speed for 22Eh.0, pair 17 low-cam rpm code 236h for 22Eh.1, pair 18 throttle byte 0B9h for 22Eh.2.

## In the code

3272..32A1 walk it with helper 5277 (flag set when the value exceeds the second byte, cleared below the first) against 0B4h, 236h and 0B9h; the flags gate the lock-up routine 32A8..3384 (P0.4). The role of each individual flag was not traced.

## In the emulator

With its values raised by a quarter: output lock-up high 48 to 61 % of the time at lift off (automatic drive). The code read this table only with the automatic gearbox, in a stall test at part throttle.

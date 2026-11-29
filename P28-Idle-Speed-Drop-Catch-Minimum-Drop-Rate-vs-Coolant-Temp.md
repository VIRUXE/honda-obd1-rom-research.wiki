**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x69DB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | µs per rev over 3 samples (shown = stored x 32) |
| How sure | High, carried from the P30 type |

Values: triplets (temperature byte, little-endian word): crank period increase over 3 samples (0B0h) that triggers the catch. Breakpoints: coolant temperature. Carried from the table at 0x677D of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown as the rise of the time of one revolution over three samples (32 us per period count).

## In the code

2DF0/2DF5: VCAL 1 with 0C1h, compared with 0B0h at 2DF6 (only while speed is falling, 21Bh.7 clear); a faster drop goes to 2E0A, which opens the valve.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Speed Drop Catch Minimum Drop Rate vs Coolant Temp|P30-Idle-Speed-Drop-Catch-Minimum-Drop-Rate-vs-Coolant-Temp]].

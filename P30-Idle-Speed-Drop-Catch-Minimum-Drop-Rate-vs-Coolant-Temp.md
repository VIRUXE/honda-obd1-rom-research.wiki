**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x677D` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | µs per rev over 3 samples (shown = stored x 32) |
| How sure | High |

Values: triplets (temperature byte, little-endian word): crank period increase over 3 samples (0B0h) that triggers the catch. Breakpoints: coolant temperature. Values shown as stored. Shown as the rise of the time of one revolution over three samples (32 us per period count).

## In the code

2DF0/2DF5: VCAL 1 with 0C1h, compared with 0B0h at 2DF6 (only while speed is falling, 21Bh.7 clear); a faster drop goes to 2E0A, which opens the valve.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Speed Drop Catch Minimum Drop Rate vs Coolant Temp|P28-Idle-Speed-Drop-Catch-Minimum-Drop-Rate-vs-Coolant-Temp]].

**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6B1B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | High |

Values: MAP code (same scale as 235h/0A7h, kPa = code x 0.36105 + 11.43): F0h at throttle 60h, 70h at throttle 20h, clamped outside (VCAL 2 layout: x high, y, x low, y). Breakpoints: throttle position (0B9h, high byte of the throttle sample), two points: 60h and 20h.

## In the code

0843..084F: when 212h.2 (code 3 stored) or 212h.4 (code 5 stored) is set the MAP sample is skipped and LB A,0B9h ; MOV X1,#tbl\_6b1b ; VCAL 2 supplies the MAP value that goes to 12Ch/235h (0869..086B) and the delta 0A8h. Not a general curve: 4 bytes, 2 points.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 MAP Sensor Failure Substitute MAP vs Throttle|P28-MAP-Sensor-Failure-Substitute-MAP-vs-Throttle]].

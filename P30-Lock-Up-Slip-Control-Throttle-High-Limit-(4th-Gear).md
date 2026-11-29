**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x652C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium |

Values: throttle sensor byte 0B9h, upper edge of the slip-control window. Breakpoints: road speed km/h.

## In the code

3248..324D: input is road speed (r4 = 0B4h), stored in 2A2h; upper bound of 22Fh.4 at 324F and read at 3543 for the solenoid B duty when 22Fh.7 is clear.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Lock-Up Slip Control Throttle High Limit (4th Gear)|P28-Lock-Up-Slip-Control-Throttle-High-Limit-(4th-Gear)]].

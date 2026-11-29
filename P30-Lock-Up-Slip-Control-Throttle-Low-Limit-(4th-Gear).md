**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x651E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium |

Values: throttle sensor byte 0B9h, lower edge of the slip-control window. Breakpoints: road speed km/h.

## In the code

3241..3246: input is road speed (r4 = 0B4h saved at 3227), stored in 2A1h; 324F..3258 set 22Fh.4 when 2A1h &lt; 0B9h &lt;= 2A2h, and 3422 uses 2A1h when 22Fh.7 is clear (ratio constant 57D6h).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Lock-Up Slip Control Throttle Low Limit (4th Gear)|P28-Lock-Up-Slip-Control-Throttle-Low-Limit-(4th-Gear)]].

**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x66A2` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium, carried from the P30 type |

Values: throttle sensor byte 0B9h, lower edge of the slip-control window. Breakpoints: road speed km/h. Carried from the table at 0x651E of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

3241..3246: input is road speed (r4 = 0B4h saved at 3227), stored in 2A1h; 324F..3258 set 22Fh.4 when 2A1h &lt; 0B9h &lt;= 2A2h, and 3422 uses 2A1h when 22Fh.7 is clear (ratio constant 57D6h).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start.

The same table in the other firmware type: [[P30 Lock-Up Slip Control Throttle Low Limit (4th Gear)|P30-Lock-Up-Slip-Control-Throttle-Low-Limit-(4th-Gear)]].

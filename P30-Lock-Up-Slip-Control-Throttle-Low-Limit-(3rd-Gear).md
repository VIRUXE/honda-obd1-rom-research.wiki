**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x6502` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium |

Values: throttle sensor byte 0B9h, lower edge of the slip-control window. Breakpoints: road speed km/h.

## In the code

3228..322C store it in 29Fh; 3235..323E set 22Fh.3 when 29Fh &lt; 0B9h &lt;= 2A0h, and 3413/342E use 29Fh - 0B9h to shape the slip target for lock-up solenoid B duty (298h -&gt; 0DFh at 35A0). Used when 22Fh.7 is set, whose speed ratio constant 397Eh against 57D6h (34E4) gives 1.53 = 3rd/4th; the gear label is inferred from that.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Lock-Up Slip Control Throttle Low Limit (3rd Gear)|P28-Lock-Up-Slip-Control-Throttle-Low-Limit-(3rd-Gear)]].

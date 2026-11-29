**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6B30` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Values: low-cam rpm code above which fuel is cut; two-point curve (VCAL 2: throttle high 6Bh, code A9h, throttle low 2Bh, code 62h = 1531 rpm). Breakpoints: throttle position 0B9h.

## In the code

17D7-17E3 enter this path on fault flag 113h.5, pending flag 099h.3 (the idle valve fault, set at 3C71) or 0CDh &lt; 10h; 17ED uses the table only when throttle 0B9h &lt; 2Bh, 17F8 VCAL 2, 17FD compares with rpm 12Dh and 1846 sets the fuel cut flag 11Ch.5. Because the input is already below the low breakpoint the result is always the low value; the high point is never reached.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in the cold drive.

The same table in the other firmware type: [[P28 Idle Valve Fault Fuel Cut RPM vs Throttle|P28-Idle-Valve-Fault-Fuel-Cut-RPM-vs-Throttle]].

**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6DEC` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: low-cam rpm code above which fuel is cut; two-point curve (VCAL 2: throttle high 6Bh, code A9h, throttle low 2Bh, code 62h = 1531 rpm). Breakpoints: throttle position 0B9h. Carried from the table at 0x6B30 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

17D7-17E3 enter this path on fault flag 113h.5, pending flag 099h.3 (the idle valve fault, set at 3C71) or 0CDh &lt; 10h; 17ED uses the table only when throttle 0B9h &lt; 2Bh, 17F8 VCAL 2, 17FD compares with rpm 12Dh and 1846 sets the fuel cut flag 11Ch.5. Because the input is already below the low breakpoint the result is always the low value; the high point is never reached.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Idle Valve Fault Fuel Cut RPM vs Throttle|P30-Idle-Valve-Fault-Fuel-Cut-RPM-vs-Throttle]].

**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6DEC` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: low-cam rpm code above which fuel is cut; two-point curve (VCAL 1: throttle high 6Bh, code A9h, throttle low 2Bh, code 62h = 1531 rpm). Breakpoints: throttle position 0B9h. Named from the P30 type's table at 0x6B30; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

193A..1964: entered on 11Bh.5, 0B1h.3 or 09Dh &lt; 10h (the idle valve fault), not with 11Ah.6 or 0B0h.2; only when throttle 0D1h &lt; 2Bh, MOV X1,#tbl\_6dec ; LB A,0D1h ; VCAL 1 ; compared with rpm 133h, above it 19AC cuts fuel. Because the input is already below the low breakpoint the result is always the low value. Read with the idle valve unplugged (iacv = none); raising it moved the fuel resume point in the lift-off from 1534 to 1912 rpm.

## In the emulator

With its values raised by a quarter: injector time -7 % at lift off (idle valve fault drive); fuel cut stop 5912 resume 1534 became stop 5912 resume 1912 rpm at lift off (idle valve fault drive); number of injections 55 to 117 at lift off (idle valve fault drive). The code read this table only with the idle valve unplugged.

The same table in the other firmware type: [[P30 Idle Valve Fault Fuel Cut RPM vs Throttle|P30-Idle-Valve-Fault-Fuel-Cut-RPM-vs-Throttle]].

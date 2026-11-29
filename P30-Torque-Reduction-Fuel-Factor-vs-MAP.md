**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6548` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: MAP code, kPa) |
| Units | (shown = stored / 256) |
| How sure | Medium |

Values: fuel factor, byte / 256 (FFh = no reduction); 7 pairs for VCAL 0 in the first 14 bytes, the remaining 24 bytes are zero and not read. Breakpoints: MAP code 12Ch.

## In the code

18D8-18E0 look it up with MAP 12Ch only while the torque-reduction cut is active (11Dh.4, set at 1137); the result goes to 154h at 194D and multiplies the fuel correction at 1D08-1D11. The feature is off in stock (116h.5 clear); the placeholder length of 38 bytes includes unused filler.

## In the emulator

With its values raised by a quarter: injector time -25 % at load (torque reduction level-2 set-up drive) and -24 % at tip in (torque reduction level-2 set-up drive) (and in 4 more legs). The code read this table only with torque reduction requested at level 2.

The same table in the other firmware type: [[P28 Torque Reduction Fuel Factor vs MAP|P28-Torque-Reduction-Fuel-Factor-vs-MAP]].

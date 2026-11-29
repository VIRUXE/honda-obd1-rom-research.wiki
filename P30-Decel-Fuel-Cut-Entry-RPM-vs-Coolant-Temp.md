**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x631F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High |

Values: low-cam rpm code (A0h = 3000 rpm cold, 5Bh = 1422 rpm hot). Breakpoints: coolant temperature (0C1h).

## In the code

3EF0/3F00 VCAL 0 on 0C1h, high byte of 17Ah (17Bh); 177C loads it while the cut is not active (11Ch.2 clear), compared with 12Dh at 17BF. Manual gearbox (216h.3 clear).

## In the emulator

With its values raised by a quarter: injector time -3 % at cold lift off (cold drive); fuel cut stop 3880 resume 2519 became - rpm at cold lift off (cold drive); number of injections 239 to 622 at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Decel Fuel Cut Entry RPM vs Coolant Temp|P28-Decel-Fuel-Cut-Entry-RPM-vs-Coolant-Temp]].

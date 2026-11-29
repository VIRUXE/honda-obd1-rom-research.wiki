**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6182` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Values: low-cam rpm code (A0h cold, 5Bh hot). Breakpoints: coolant temperature (0C1h).

## In the code

3F0E/3F20 VCAL 0, high byte of 1EAh (1EBh); 18FC loads it while 123h.5 is clear, compared with 12Dh at 5A5E. Manual (216h.3 clear). Bytes identical to 631F.

## In the emulator

With its values raised by a quarter: injector time +12 % at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Decel Lean-Out Entry RPM vs Coolant Temp|P28-Decel-Lean-Out-Entry-RPM-vs-Coolant-Temp]].

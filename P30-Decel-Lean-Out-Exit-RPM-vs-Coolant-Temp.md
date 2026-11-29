**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6190` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Values: low-cam rpm code (8Eh cold, 3Eh hot). Breakpoints: coolant temperature (0C1h).

## In the code

3F0B/3F1A VCAL 0, low byte of word 1EAh (5FBC); 18F5 loads it when flag 123h.5 (reduction active) is set, 5A5E compares it with 12Dh; above it 1919 sets fuel factor 154h to F3h (DAh automatic), applied as x 154h / 256 at 1D08. Manual (216h.3 clear). Calling the reduction a decel lean-out is my reading.

## In the emulator

With its values raised by a quarter: injector time +1 % at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Decel Lean-Out Exit RPM vs Coolant Temp|P28-Decel-Lean-Out-Exit-RPM-vs-Coolant-Temp]].

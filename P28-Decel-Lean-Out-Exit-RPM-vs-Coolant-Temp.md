**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x629D` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium, carried from the P30 type |

Values: low-cam rpm code (8Eh cold, 3Eh hot). Breakpoints: coolant temperature (0C1h). Carried from the table at 0x6190 of the P30 type, whose code this was read from (the tables were paired by order, bytes 93%); the RAM addresses named are that ROM's.

## In the code

3F0B/3F1A VCAL 0, low byte of word 1EAh (5FBC); 18F5 loads it when flag 123h.5 (reduction active) is set, 5A5E compares it with 12Dh; above it 1919 sets fuel factor 154h to F3h (DAh automatic), applied as x 154h / 256 at 1D08. Manual (216h.3 clear). Calling the reduction a decel lean-out is my reading.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Decel Lean-Out Exit RPM vs Coolant Temp|P30-Decel-Lean-Out-Exit-RPM-vs-Coolant-Temp]].

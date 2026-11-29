**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6363` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | High |

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 17Ch. Breakpoints: engine speed (low-cam rpm code 12Dh).

## In the code

1767 selects it while no cut is active (11Ch.2 clear); VCAL 0 at 1772, minus 17Ch, compared with MAP 12Ch at 5984 into 126h.0, which blocks the decel fuel cut at 1856. Also read at 1928 (plus 2) for the 5 percent decel lean-out 154h = F3h, and at 5A9E (plus 10h).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Decel Fuel Cut MAP Threshold vs RPM|P28-Decel-Fuel-Cut-MAP-Threshold-vs-RPM]].

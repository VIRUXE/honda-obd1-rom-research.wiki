**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x6357` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | High |

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 17Ch. Breakpoints: engine speed (low-cam rpm code 12Dh).

## In the code

176D selects it while the decel fuel cut is active (11Ch.2 set); 8 counts higher than the entry table, so fuel resumes at a higher manifold pressure. Same compare at 1772-5984 into 126h.0. Also read at 1930 while the decel lean-out flag 123h.5 is set.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Decel Fuel Cut MAP Threshold vs RPM (Cut Active)|P28-Decel-Fuel-Cut-MAP-Threshold-vs-RPM-(Cut-Active)]].

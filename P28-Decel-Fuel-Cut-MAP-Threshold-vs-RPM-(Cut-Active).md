**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x6477` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | High, carried from the P30 type |

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 17Ch. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x6357 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

176D selects it while the decel fuel cut is active (11Ch.2 set); 8 counts higher than the entry table, so fuel resumes at a higher manifold pressure. Same compare at 1772-5984 into 126h.0. Also read at 1930 while the decel lean-out flag 123h.5 is set.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Decel Fuel Cut MAP Threshold vs RPM (Cut Active)|P30-Decel-Fuel-Cut-MAP-Threshold-vs-RPM-(Cut-Active)]].

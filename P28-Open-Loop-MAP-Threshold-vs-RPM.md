**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x622F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 8 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | High, carried from the P30 type |

Values: MAP code threshold (kPa = code x 0.36105 + 11.43); the code lowers it by the barometric offset 16Eh, or by 20h when the coolant is very hot. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x6122 of the P30 type, whose code this was read from (the tables were paired by code 4, order); the RAM addresses named are that ROM's.

## In the code

15BD-15C7 looks it up with 12Dh (15C0 also compares the rpm with its 1000 rpm breakpoint byte at +0Ch for flag 127h.3); 15CC-15EF subtract the offsets, 1619-1623 compare with MAP 12Ch into 128h.3 with 8 counts of hysteresis; 16AC-16FF use that flag to leave closed loop and apply the enrichment factor 152h.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Open Loop MAP Threshold vs RPM|P30-Open-Loop-MAP-Threshold-vs-RPM]].

**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6122` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 8 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | High |

Values: MAP code threshold (kPa = code x 0.36105 + 11.43); the code lowers it by the barometric offset 16Eh, or by 20h when the coolant is very hot. Breakpoints: engine speed (low-cam rpm code 12Dh).

## In the code

15BD-15C7 looks it up with 12Dh (15C0 also compares the rpm with its 1000 rpm breakpoint byte at +0Ch for flag 127h.3); 15CC-15EF subtract the offsets, 1619-1623 compare with MAP 12Ch into 128h.3 with 8 counts of hysteresis; 16AC-16FF use that flag to leave closed loop and apply the enrichment factor 152h.

## In the emulator

With its values raised by a quarter: idle valve duty +4.5 points at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Open Loop MAP Threshold vs RPM|P28-Open-Loop-MAP-Threshold-vs-RPM]].

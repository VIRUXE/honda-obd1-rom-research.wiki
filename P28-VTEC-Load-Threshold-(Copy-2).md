**obd1-p28.xdf**, category [[P28 VTEC|P28-VTEC]]. Address `0x6558` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | Hand-named, read from the code |

The manifold pressure VTEC needs between the two On speeds, by engine speed. Goes with Copy 2 of VTEC Switch Points.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 VTEC Load Threshold (Copy 2)|P30-VTEC-Load-Threshold-(Copy-2)]].

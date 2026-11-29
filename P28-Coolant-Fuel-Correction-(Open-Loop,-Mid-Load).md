**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x78BD` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature at mid load in open loop, blended with the light-load and high-load curves by manifold pressure (0x7884 to 0x788D, kept in 1FEh). 1.00 changes nothing. Among the instructions (0x78BD) in the ROM with number 304.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

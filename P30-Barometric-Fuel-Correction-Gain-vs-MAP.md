**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x61CA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: MAP code, kPa) |
| Units | x (shown = 1 + stored / 512) |
| How sure | High |

Values: gain on the barometric correction, gain = 1 + byte / 512 (stock DAh below code 10h falling to 00h from code 70h). Breakpoints: MAP code 12Ch. Values shown as stored. Shown as the gain itself, 1 + byte / 512.

## In the code

1C99-1C9E look it up with 12Ch; 1C9F-1CB6 multiply (200h + value) by the barometric factor 156h (table 61BE read with 0A4h at 3FC2), divide by 512, add 200h and store the fuel factor 14Eh, multiplied into the pulse at 1D31. The placeholder's manifold pressure input is right.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Barometric Fuel Correction Gain vs MAP|P28-Barometric-Fuel-Correction-Gain-vs-MAP]].

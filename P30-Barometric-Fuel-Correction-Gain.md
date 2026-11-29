**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x61BE` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | % (shown = stored / 5.12) |
| How sure | High |

Values: gain byte (0 at F8h and above, 32h at 90h and below). Breakpoints: barometric sample (0A4h). Values shown as stored. Shown as the percentage of fuel added, before the gain by MAP: the correction is B / 512 of the fuel times that gain.

## In the code

3FC2..3FC8 VCAL 0 on 0A4h, stored in 156h; 1C99..1CB6 multiplies it by the MAP curve tbl\_61ca and adds 200h to form the fuel multiplier word 14Eh used at 1D31. eCtune has a BaroFuelTable (stride 2). Placeholder input is right.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Barometric Fuel Correction Gain|P28-Barometric-Fuel-Correction-Gain]].

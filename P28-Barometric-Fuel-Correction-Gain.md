**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x62CB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | % (shown = stored / 5.12) |
| How sure | High, carried from the P30 type |

Values: gain byte (0 at F8h and above, 32h at 90h and below). Breakpoints: barometric sample (0A4h). Carried from the table at 0x61BE of the P30 type, whose code this was read from (the tables were paired by order, bytes 92%); the RAM addresses named are that ROM's. Values shown as stored. Shown as the percentage of fuel added, before the gain by MAP: the correction is B / 512 of the fuel times that gain.

## In the code

3FC2..3FC8 VCAL 0 on 0A4h, stored in 156h; 1C99..1CB6 multiplies it by the MAP curve tbl\_61ca and adds 200h to form the fuel multiplier word 14Eh used at 1D31. eCtune has a BaroFuelTable (stride 2). Placeholder input is right.

## In the emulator

With its values raised by a quarter: injector time +1 % at lift off (automatic drive); spark +0.6° at stall test (automatic drive).

The same table in the other firmware type: [[P30 Barometric Fuel Correction Gain|P30-Barometric-Fuel-Correction-Gain]].

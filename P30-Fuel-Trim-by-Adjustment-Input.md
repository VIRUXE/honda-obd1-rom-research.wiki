**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x638B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 2 x 6 words |
| Units | (shown = stored / 32768) |
| How sure | Medium |

Values: 12 words, factor / 32768 (7852h = 0.94 .. 87AEh = 1.06): words 0..5 indexed by input / 48 above the rpm gate, words 6..11 by the folded remainder (input mod 48, mirrored on odd steps, / 9) below it.

## In the code

4079..40A8: analog input 3C2h (wiki 'unused analog input'; F0h and above read as 76h) is split by DIVB 30h; 223h.1 (rpm code above AAh/B0h, about 3400 rpm) picks the half; the word goes to 150h and multiplies the fuel at 1D2B. Bypassed (8000h, input used as ignition trim 241h instead) when bit 1 of option 6000 is set; stock 6000 = 0.

## In the emulator

With its values raised by a quarter: injector time +24 % at coast 2 (second warm drive) and +24 % at lift off (and in 39 more legs).

The same table in the other firmware type: [[P28 Fuel Trim by Adjustment Input|P28-Fuel-Trim-by-Adjustment-Input]].

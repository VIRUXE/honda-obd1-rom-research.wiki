**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x64B5` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 6 words |
| Units | (shown = stored / 32768) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 12 words, factor / 32768 (7852h = 0.94 .. 87AEh = 1.06): words 0..5 indexed by input / 48 above the rpm gate, words 6..11 by the folded remainder (input mod 48, mirrored on odd steps, / 9) below it. Carried from the table at 0x638B of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

4079..40A8: analog input 3C2h (wiki 'unused analog input'; F0h and above read as 76h) is split by DIVB 30h; 223h.1 (rpm code above AAh/B0h, about 3400 rpm) picks the half; the word goes to 150h and multiplies the fuel at 1D2B. Bypassed (8000h, input used as ignition trim 241h instead) when bit 1 of option 6000 is set; stock 6000 = 0.

## In the emulator

With its values raised by a quarter: injector time +329 % at cold lift off (cold drive) and +24 % at coast 2 (second warm drive) (and in 39 more legs); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Fuel Trim by Adjustment Input|P30-Fuel-Trim-by-Adjustment-Input]].

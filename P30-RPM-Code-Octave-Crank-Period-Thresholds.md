**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6D08` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 5 words |
| Units | per column: 1000 rpm: RPM; 2000 rpm: RPM; 4000 rpm: RPM; 8000 rpm: RPM; End: as stored |
| How sure | High |

Values: 5 little-endian crank period words, rpm = 1875000 / value: 0753h (1000 rpm), 03A9h (2000), 01D4h (4000), 00EAh (8000), 0000h terminator. Values shown as stored. Shown as engine speed (rpm = 1875000 / word); the last word is the 0000h end mark.

## In the code

07B5..07C8: the crank period 0ACh (er2) is compared with each word in turn (LC A,[DP] ; CMP er2,A); each step halves the divisor (SRL er0 / ROR X1) and adds 40h to the code in er3, giving the low-cam rpm code stored in 12Dh/236h at 07F8..07FA. Agrees with the README encoding table.

## In the emulator

With its values raised by a quarter: injector time +3 % at idle again (second warm drive) and +3 % at lift off (automatic drive) (and in 3 more legs); spark +2.5° at idle neutral 2 (automatic drive) and +2.3° at idle brake (second warm drive) (and in 10 more legs); idle valve duty +4.4 points at cold lift off (cold drive) and +0.8 points at coast 2 (second warm drive) (and in 3 more legs); 2 more kinds of output changed.

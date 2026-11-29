**obd1-p28.xdf**, category [[P28 Outputs|P28-Outputs]]. Address `0x60F9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Low |

Values: option byte, FF = disabled (stock); 00 = output P0.3 is also driven low on a stored coolant sensor fault or when the raw coolant sample 3D0h is below the inline threshold at 4CF0/4CFA (FFh in stock).

## In the code

Not in the P30 type (its 439A-43A9 has no such test). 4CDC-4D09: SB PSWL.4 ; needs 217h.6 set and 217h.4 clear ; LCB A,tbl\_60f9 ; JNE 4D09 skips ; else JBS 212h.5 (fault bit, code 6 by position) or [3D0h] below the threshold (latched in 2BDh) -&gt; RB PSWL.4. PSWL.4 is written to P0.3 at 4DB1-4DB3. That P0.3 is the radiator fan output is the wiki's name; 3D0h is the coolant A/D slot (3C8h in the P30 type) by the +8 shift. The same PSWL.4 is cleared by the electrical-load logic at 4D32/4D4B, so the output role is not certain.

## In the emulator

With the switch the other way: injector time +248 % at cold lift off (cold drive); output fan off high 100 to 0 % of the time at tip in and 100 to 0 % of the time at tepid idle (cold drive) (and in 43 more legs); fuel cut stop 3802 resume 2519 became stop 3897 resume 2519 rpm at cold lift off (cold drive).

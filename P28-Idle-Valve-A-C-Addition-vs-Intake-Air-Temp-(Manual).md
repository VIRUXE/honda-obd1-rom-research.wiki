**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6AC9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: 5 triplets (temperature byte, little-endian word): idle valve opening word, before the speed factor 6AD8h. Stock bytes equal 6ABAh. Breakpoints: intake air temperature (0D8h).

## In the code

Same table as the P30 type's 6853h (hint confirmed). 7D3C MOV X1,#6AC9h is kept when 216h.3 is clear (manual, 7DCC -&gt; 31DB) and, in this firmware, also for an automatic in park/neutral (211h.5 set, 31D5); same use as 6ABAh. Placeholder gives no input; it is intake air temperature.

## In the emulator

With its values raised by a quarter: idle valve duty +0.6 points at idle ac.

The same table in the other firmware type: [[P30 Idle Valve A/C Addition vs Intake Air Temp (Manual)|P30-Idle-Valve-A-C-Addition-vs-Intake-Air-Temp-(Manual)]].

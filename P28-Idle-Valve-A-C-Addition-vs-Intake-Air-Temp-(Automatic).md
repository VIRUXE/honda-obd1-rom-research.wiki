**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6ABA` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: 5 triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command), before the speed factor 6AD8h. Stock 0700h cold to 1180h hot. Breakpoints: intake air temperature (0D8h).

## In the code

Same table as the P30 type's 6844h (hint confirmed). 7D39: only while 226h.4 is set (A/C on, set at 4C28); 7DCC/31D5: used for an automatic (216h.3) with the park/neutral input 211h.5 clear; LB A,0D8h ; VCAL 0 at 31DB..31DD, times 6AD8h at 31ED, plus the switch-on step [37Eh], stored in 282h (3224).

## In the emulator

With its values raised by a quarter: idle valve duty +1.1 points at cruise ac (automatic A/C drive) and +0.6 points at idle ac in gear (automatic A/C drive). The code read this table only with the automatic gearbox and the A/C on in gear.

The same table in the other firmware type: [[P30 Idle Valve A/C Addition vs Intake Air Temp (Automatic)|P30-Idle-Valve-A-C-Addition-vs-Intake-Air-Temp-(Automatic)]].

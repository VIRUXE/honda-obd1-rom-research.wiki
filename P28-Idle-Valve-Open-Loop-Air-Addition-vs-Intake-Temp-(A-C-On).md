**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x69B7` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: 6 triplets (temperature byte, little-endian word): idle valve opening word added to the base opening 264h. Stock 0180h cold, 0200h at 3Ch, 0300h at 2Eh, 0600h at 28h, 0900h hot. Breakpoints: intake air temperature (0D8h).

## In the code

3569..356E: JBR 21Bh.0 ; LB A,#32h ; MOV X1,#69B7h: taken with timer value 32h instead of 14h when 21Bh.0 is set (A/C clutch on, set at 4C33 where P0.0 is driven); same use as 69A5h.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and A/C drives. The code read this table only with the A/C on through a lift-off and back to idle, with the automatic gearbox and the A/C on in gear.

**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x65E4` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 4 words |
| Units | km/h per 1000 rpm (shown = 30141.4 / stored) |
| How sure | Medium |

Values: 8 little-endian words. Words 0-3 for estimated gear 4, 3, 2, 1: the estimate is lowered by one when crank period 0C4h is below speed word 0CEh x 256 / value (engine too fast for the gear). Words 4-7 for gear 4, 3, 2, 1: raised by one (up to 4, or 3 in D3) when 0C4h is at or above 0CEh x 256 / value. Stock 0475h 06B0h 0C43h 3ADEh, 032Eh 0453h 0666h 0B51h. Values shown as stored. Shown as road speed per 1000 rpm (30141.4 / word): the estimate compares the crank period with the speed word x 256 / value.

## In the code

38F3 MOV DP,#tbl\_65e4, INC DP twice per gear stepped down (392D, 3947, 3950). 3958-39B1, only with 218h.2 set, timer 2E2h run out and 22Eh.2 set: LC A,8[DP] ; DIV with 0CEh ; CMP 0C4h,A ; JGE 39A7 raises r7 ; else LC A,[DP] ; DIV ; CMP 0C4h,A ; JGE keeps ; DECB r7. r7 is stored as 2B2h (39B5), tested by the lock-up logic at 3A08. That 0CEh is the road speed pulse period is inferred from this use. Not in the P30 type.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start.

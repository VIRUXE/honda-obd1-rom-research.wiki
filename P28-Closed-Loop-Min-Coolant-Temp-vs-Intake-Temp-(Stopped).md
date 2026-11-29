**obd1-p28.xdf**, category [[P28 Closed Loop|P28-Closed-Loop]]. Address `0x61C3` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | °C (temperature byte) |
| How sure | Medium |

Values: coolant sensor byte the coolant must be below, i.e. warmer than (3Ch at DDh, 5Ch at A9h); layout x high, y, x low, y. Breakpoints: intake air temperature (0D8h), 2 points, clamped.

## In the code

Same job as the P30 type's 60C8 (hint confirmed). 4921-493C: MOV X1,#tbl\_61c3 kept when road speed 0CCh is below 0Fh (15 km/h) ; LB A,0D8h ; VCAL 1 (the two-point lookup of this ROM) ; CMPB 0D9h,A ; MB 219h.1,C. 219h.1 (121h.1) is tested at 1C02 and 1E06 in the closed-loop routine and at 4AC7; that it is the closed-loop permission is carried from the P30 type's 219h.2.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Closed Loop Min Coolant Temp vs Intake Temp (Stopped)|P30-Closed-Loop-Min-Coolant-Temp-vs-Intake-Temp-(Stopped)]].

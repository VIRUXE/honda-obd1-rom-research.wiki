**obd1-p28.xdf**, category [[P28 Closed Loop|P28-Closed-Loop]]. Address `0x61C7` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | °C (temperature byte) |
| How sure | Medium |

Values: coolant sensor byte the coolant must be below (44h at DDh, A1h at A9h). Breakpoints: intake air temperature (0D8h), 2 points, clamped.

## In the code

Same job as the P30 type's 60CC (hint confirmed), but here it covers only 15 to 55 km/h: 4924-4931 select it when 0CCh is 0Fh or more and below 38h; same use as 61C3h (VCAL 1 on 0D8h at 4938, 219h.1 at 493C).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Closed Loop Min Coolant Temp vs Intake Temp (Moving)|P30-Closed-Loop-Min-Coolant-Temp-vs-Intake-Temp-(Moving)]].

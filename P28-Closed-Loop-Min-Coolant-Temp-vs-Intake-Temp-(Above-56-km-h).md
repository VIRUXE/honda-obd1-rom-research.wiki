**obd1-p28.xdf**, category [[P28 Closed Loop|P28-Closed-Loop]]. Address `0x61CB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | °C (temperature byte) |
| How sure | Medium |

Values: coolant sensor byte the coolant must be below (57h at DDh, 94h at A9h). Breakpoints: intake air temperature (0D8h), 2 points, clamped.

## In the code

Third curve of the set, not in the P30 type (it has two): 492D-4933 select it when road speed 0CCh is 38h (56 km/h) or more; same use as 61C3h (VCAL 1 on 0D8h at 4938, CMPB 0D9h,A, 219h.1 at 493C).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

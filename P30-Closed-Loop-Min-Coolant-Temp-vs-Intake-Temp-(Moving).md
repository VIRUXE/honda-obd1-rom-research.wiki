**obd1-p30.xdf**, category [[P30 Closed Loop|P30-Closed-Loop]]. Address `0x60CC` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | °C (temperature byte) |
| How sure | Medium |

Values: coolant sensor byte the coolant must be below (2Eh at B5h, 87h at A9h). Breakpoints: intake air temperature (0C0h), 2 points, clamped.

## In the code

Same use as 60C8 (219h.2, 1A73, 41C6); 404F selects it when 0B4h is 15 km/h or more.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Closed Loop Min Coolant Temp vs Intake Temp (Moving)|P28-Closed-Loop-Min-Coolant-Temp-vs-Intake-Temp-(Moving)]].

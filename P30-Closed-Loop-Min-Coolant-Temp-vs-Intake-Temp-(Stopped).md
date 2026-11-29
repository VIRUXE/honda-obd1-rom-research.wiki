**obd1-p30.xdf**, category [[P30 Closed Loop|P30-Closed-Loop]]. Address `0x60C8` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | °C (temperature byte) |
| How sure | Medium |

Values: coolant sensor byte the coolant must be below, i.e. warmer than (28h at AEh, 5Ch at A1h). Breakpoints: intake air temperature (0C0h), 2 points, clamped.

## In the code

4046..4058: VCAL 2 on 0C0h, then CMPB 0C1h, A sets 219h.2; 1A73 holds the feedback at 8000h (open loop) while 119h.2 is clear, and 41C6 uses it in the oxygen-sensor heater logic. Selected when road speed 0B4h is below 15 km/h (4049).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Closed Loop Min Coolant Temp vs Intake Temp (Stopped)|P28-Closed-Loop-Min-Coolant-Temp-vs-Intake-Temp-(Stopped)]].

**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x686C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: 9 triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

## In the code

2D39: reached only for an automatic (2D12) with the park/neutral input 211h.5 clear (5CF8); VCAL 1 with 0C1h; the result, or the larger value from 6887h when warm, is stored in 264h and added to the command at 30F5.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, with EGR switched on and its thresholds in the code opened, with the EGR test command forced, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Idle Valve In-Gear Addition vs Coolant Temp (Automatic)|P28-Idle-Valve-In-Gear-Addition-vs-Coolant-Temp-(Automatic)]].

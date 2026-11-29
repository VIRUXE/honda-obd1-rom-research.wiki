**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x633B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High |

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h).

## In the code

Same use as 631F (17Bh, read at 177C); 3EF9 selects it when 216h.3 is set. Bytes identical to 631F.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, with EGR switched on and its thresholds in the code opened, with the EGR test command forced, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Decel Fuel Cut Entry RPM vs Coolant Temp (Automatic)|P28-Decel-Fuel-Cut-Entry-RPM-vs-Coolant-Temp-(Automatic)]].

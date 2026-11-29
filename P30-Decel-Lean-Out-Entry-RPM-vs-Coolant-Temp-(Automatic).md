**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x619E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h).

## In the code

Same use as 6182 (1EBh, 18FC); 3F17 selects it when 216h.3 is set.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, with EGR switched on and its thresholds in the code opened, with the EGR test command forced, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Decel Lean-Out Entry RPM vs Coolant Temp (Automatic)|P28-Decel-Lean-Out-Entry-RPM-vs-Coolant-Temp-(Automatic)]].

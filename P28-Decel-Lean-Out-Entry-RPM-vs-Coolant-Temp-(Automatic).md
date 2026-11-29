**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x62AB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium, carried from the P30 type |

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x619E of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

Same use as 6182 (1EBh, 18FC); 3F17 selects it when 216h.3 is set.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

The same table in the other firmware type: [[P30 Decel Lean-Out Entry RPM vs Coolant Temp (Automatic)|P30-Decel-Lean-Out-Entry-RPM-vs-Coolant-Temp-(Automatic)]].

**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x63E4` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | µs per kPa (shown = stored x 1.6 / 0.36105) |
| How sure | Medium, carried from the P30 type |

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x62E3 of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown as microseconds of injector time per kPa of MAP change over three firings: gain x change / 2 injector counts of 3.2 us, the change capped at 8.7 kPa rising and 5.8 kPa falling.

## In the code

Same use as 62F1 (174h, 1DAF); 402E selects it when 216h.3 is clear. Input is coolant temperature (r2 = 0C1h).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 MAP Fall Fuel Gain vs Coolant Temp|P30-MAP-Fall-Fuel-Gain-vs-Coolant-Temp]].

**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x62C7` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | µs per kPa (shown = stored x 1.6 / 0.36105) |
| How sure | Medium |

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Values shown as stored. Shown as microseconds of injector time per kPa of MAP change over three firings: gain x change / 2 injector counts of 3.2 us, the change capped at 8.7 kPa rising and 5.8 kPa falling.

## In the code

Same use as 62D5 (173h, 5B5D, 1DBA); 4021 selects it when the automatic flag 216h.3 is clear.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 MAP Rise Fuel Gain vs Coolant Temp|P28-MAP-Rise-Fuel-Gain-vs-Coolant-Temp]].

**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x640E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | µs per kPa (shown = stored x 1.6 / 0.36105) |
| How sure | Medium |

Values: gain byte multiplying the MAP change 0C1h (limited to 18h): 80h cold to 08h hot. Breakpoints: coolant temperature (0D9h), 7 points. Values shown as stored. Shown as microseconds of injector time per kPa of MAP change over three firings: gain x change / 2 injector counts of 3.2 us, the change capped at 8.7 kPa rising and 5.8 kPa falling.

## In the code

Manual partner of 6400h: 46AA-46AD select it when 216h.3 is clear; same use (CAL 5839 at 46B0, 18Dh, 1FE2-2006, 146h). Not a table of the P30 type.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 MAP Rise Fuel Gain vs Coolant (Above 2000 rpm)|P30-MAP-Rise-Fuel-Gain-vs-Coolant-(Above-2000-rpm)]].

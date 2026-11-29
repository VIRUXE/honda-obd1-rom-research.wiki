**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x62F1` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | µs per kPa (shown = stored x 1.6 / 0.36105) |
| How sure | Medium |

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Values shown as stored. Shown as microseconds of injector time per kPa of MAP change over three firings: gain x change / 2 injector counts of 3.2 us, the change capped at 8.7 kPa rising and 5.8 kPa falling.

## In the code

4028..4032 VCAL 0 (input is r2 = 0C1h, which the placeholder lacked), stored in 174h; 1DAF loads it when MAP is falling (11Bh.5 clear), x min(0A9h, 10h), then VCAL 7 at 1DC2 (taken to be a negation), stored in 13Eh. Kept when 216h.3 is set (402B).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 MAP Fall Fuel Gain vs Coolant Temp (Automatic)|P28-MAP-Fall-Fuel-Gain-vs-Coolant-Temp-(Automatic)]].

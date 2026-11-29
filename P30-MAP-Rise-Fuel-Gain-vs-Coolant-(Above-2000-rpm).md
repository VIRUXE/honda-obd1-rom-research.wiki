**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x5B8E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | µs per kPa (shown = stored x 1.6 / 0.36105) |
| How sure | Hand-named, read from the code |

The same with the manual gearbox (0x5B73). Among the instructions (0x5B8E) in the ROM with number 230; the P28 type keeps it at 0x640E. Shown as stored. Shown as microseconds of injector time per kPa of MAP change over three firings: gain x change / 2 injector counts of 3.2 us, the change capped at 8.7 kPa rising and 5.8 kPa falling.

The same table in the other firmware type: [[P28 MAP Rise Fuel Gain vs Coolant (Above 2000 rpm)|P28-MAP-Rise-Fuel-Gain-vs-Coolant-(Above-2000-rpm)]].

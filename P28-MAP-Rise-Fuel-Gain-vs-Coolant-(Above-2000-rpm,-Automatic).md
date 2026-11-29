**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6400` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | µs per kPa (shown = stored x 1.6 / 0.36105) |
| How sure | Medium |

Values: gain byte multiplying the MAP change 0C1h (limited to 18h): 80h cold to 10h hot. Breakpoints: coolant temperature (0D9h), 7 points. Values shown as stored. Shown as microseconds of injector time per kPa of MAP change over three firings: gain x change / 2 injector counts of 3.2 us, the change capped at 8.7 kPa rising and 5.8 kPa falling.

## In the code

Not a table of the P30 type (there the gain above 2000 rpm is a curve inside the code at 5B80). 46A7-46B3: MOV X1,#tbl\_6400 kept when 216h.3 (automatic) is set ; CAL 5839 on 0D9h ; STB A,18Dh. 1FE2-2006: with MAP rising (123h.5) r0 = 18Dh when rpm code 133h is 80h or more (18Bh from 63C8h/63D6h below that) ; MULB with min(0C1h,18h) ; SRL ; ST A,146h, the transient fuel term. Placeholder input is right.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 MAP Rise Fuel Gain vs Coolant (Above 2000 rpm, Automatic)|P30-MAP-Rise-Fuel-Gain-vs-Coolant-(Above-2000-rpm,-Automatic)]].

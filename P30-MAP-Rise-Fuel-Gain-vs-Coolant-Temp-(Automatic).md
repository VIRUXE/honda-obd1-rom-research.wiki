**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x62D5` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | µs per kPa (shown = stored x 1.6 / 0.36105) |
| How sure | Medium |

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Values shown as stored. Shown as microseconds of injector time per kPa of MAP change over three firings: gain x change / 2 injector counts of 3.2 us, the change capped at 8.7 kPa rising and 5.8 kPa falling.

## In the code

401B..4025 VCAL 0, stored in 173h; 5B5D loads it below rpm code 80h (2000 rpm) when MAP is rising (11Bh.5), 1DB4..1DC6 multiplies it by min(0A9h, 18h) and stores 13Eh. Kept when 216h.3 is set (401E). Above 2000 rpm the curve in code at 5B80/5B8E (1EEh) is used instead.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 MAP Rise Fuel Gain vs Coolant Temp (Automatic)|P28-MAP-Rise-Fuel-Gain-vs-Coolant-Temp-(Automatic)]].

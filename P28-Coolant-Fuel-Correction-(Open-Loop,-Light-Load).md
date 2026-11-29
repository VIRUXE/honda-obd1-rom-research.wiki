**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x611E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

Fuel multiplier by coolant temperature. 1.00 changes nothing; more is richer. This ROM blends three curves by manifold pressure, in open loop and again in closed loop: a light-load, a mid-load and a high-load one, between the three pressures of Coolant Fuel Correction MAP Blend Points (0x1E6C to 0x1ED6, 0x7843 to 0x7882). This is the light-load curve of open loop (kept in 16Ah).

The same table in the other firmware type: [[P30 Coolant Fuel Correction (Open Loop, Light Load)|P30-Coolant-Fuel-Correction-(Open-Loop,-Light-Load)]].

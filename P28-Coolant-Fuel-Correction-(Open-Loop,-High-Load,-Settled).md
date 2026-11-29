**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6164` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

The level the high-load open-loop coolant correction fades to: the difference between that curve and this one is cut by a fortieth on each pass once the conditions at 0x1E94 to 0x1EB7 hold (kept in 16Fh; 0x1EB9 to 0x1ECC, 0x7863).

The same table in the other firmware type: [[P30 Coolant Fuel Correction (Open Loop, High Load, Settled)|P30-Coolant-Fuel-Correction-(Open-Loop,-High-Load,-Settled)]].

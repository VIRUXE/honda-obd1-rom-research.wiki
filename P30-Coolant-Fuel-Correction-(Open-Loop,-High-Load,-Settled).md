**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x5C1D` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 64) |
| How sure | Hand-named, read from the code |

The level the high-load open-loop coolant correction fades to after the start (0x5C08 to 0x5C0E, kept in 1ECh): the difference between the two is cut by FAh/256 on each pass (0x5BF3 to 0x5BFF, 0x5C13). 1.00 changes nothing. Among the instructions (0x5C1D) in the ROM with number 230; the P28 type keeps it at 0x6164 with the same bytes.

The same table in the other firmware type: [[P28 Coolant Fuel Correction (Open Loop, High Load, Settled)|P28-Coolant-Fuel-Correction-(Open-Loop,-High-Load,-Settled)]].

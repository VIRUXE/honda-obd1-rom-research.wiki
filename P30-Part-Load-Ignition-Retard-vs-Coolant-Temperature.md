**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A28` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out by coolant temperature at part load. It applies only with the option byte 6007 on, above about 1900 rpm, with the intake air warmer than about 12 °C and the flags 21Ah.3 set and 21Ah.4, 21Dh.5 and 213h.1 clear; it comes in a degree at a time and fades out between the two manifold pressures of Part Load Ignition Retard MAP Fade Points (0x0BF6 to 0x0C25). CROME calls this one retard when the intake air is cold.

## In the emulator

With its values raised by a quarter: spark -0.4° at cruise rich and -0.4° at cruise lean (and in 2 more legs).

The same table in the other firmware type: [[P28 Part Load Ignition Retard vs Coolant Temperature|P28-Part-Load-Ignition-Retard-vs-Coolant-Temperature]].

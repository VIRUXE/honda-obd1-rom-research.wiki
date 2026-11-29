**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6CAC` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out by coolant temperature at part load (0x45DE, kept in 256h). It applies only with option flag 227h.7 on, above low-cam rpm code 70h (78h to start), with the intake air byte under B5h, flag 21Ah.2 set and 21Ah.3, 21Dh.5 and 213h.1 clear; it comes in a degree at a time (0x0C62 to 0x0C6C, kept in 23Ah) and fades out between the two manifold pressures of Part Load Ignition Retard MAP Fade Points. CROME calls the matching P30 curve retard when the intake air is cold.

## In the emulator

With its values raised by a quarter: spark -0.4° at lift off and -0.4° at cruise rich (and in 3 more legs).

The same table in the other firmware type: [[P30 Part Load Ignition Retard vs Coolant Temperature|P30-Part-Load-Ignition-Retard-vs-Coolant-Temperature]].

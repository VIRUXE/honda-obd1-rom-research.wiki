**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A6F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out by intake air temperature. It applies above about 1800 rpm with the manifold pressure over about 68 kPa (0x3E14 to 0x3E3C). CROME calls this one retard by intake air temperature.

## In the emulator

With its values raised by a quarter: spark -0.5° at tip in and -0.5° at steady load (second warm drive) (and in 6 more legs); dwell -3 % at steady load (second warm drive).

The same table in the other firmware type: [[P28 Hot Intake Air Ignition Retard|P28-Hot-Intake-Air-Ignition-Retard]].

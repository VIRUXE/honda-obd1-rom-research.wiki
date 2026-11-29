**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6CF2` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Degrees of ignition taken out by intake air temperature (0x470B to 0x4713, kept in 23Ch). It applies only with flags 221h.0 and 221h.1 set (manifold pressure code 237h over a limit near 9Ch) and 213h.1 clear. CROME calls the matching P30 curve retard by intake air temperature.

## In the emulator

With its values raised by a quarter: spark -0.5° at steady load (second warm drive) and -0.5° at stall test (automatic drive) (and in 6 more legs); dwell -3 % at steady load (second warm drive).

The same table in the other firmware type: [[P30 Hot Intake Air Ignition Retard|P30-Hot-Intake-Air-Ignition-Retard]].

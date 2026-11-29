**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A53` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 4 bytes |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | Hand-named, read from the code |

The manifold pressures between which the Light Load and High Load curves of the cold advance and of the hot retard are blended: at the high point and above the High Load curve is used alone, at the low point and below the Light Load one (0x0BD0, 0x4E4E).

## In the emulator

With its values raised by a quarter: spark +2.1° at cold tip in (cold drive).

The same table in the other firmware type: [[P28 Ignition Temperature Correction MAP Blend Points|P28-Ignition-Temperature-Correction-MAP-Blend-Points]].

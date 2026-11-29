**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6CD6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 2 x 2 bytes |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | Hand-named, read from the code |

The manifold pressures between which the Light Load and High Load curves of the hot retard and of the cold advance are blended: at the high point and above the High Load curve is used alone, at the low point and below the Light Load one (0x0C16 to 0x0C28 with the blend at 0x5821, which reads the two bytes of a row together). The first row is used while the engine is hot (221h.2 set), the second otherwise.

## In the emulator

With its values raised by a quarter: spark +2.1° at cold tip in (cold drive).

The same table in the other firmware type: [[P30 Ignition Temperature Correction MAP Blend Points|P30-Ignition-Temperature-Correction-MAP-Blend-Points]].

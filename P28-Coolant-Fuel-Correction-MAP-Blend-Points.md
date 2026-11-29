**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x78B1` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 4 x 3 bytes |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | Hand-named, read from the code |

The three manifold pressures (MAP code 132h) between which the light-load, mid-load and high-load coolant fuel curves are blended (0x1E79 to 0x1E8E, 0x7843 to 0x7882): at the high point and above the High Load curve is used alone, between the high and mid points it is blended with the Mid Load curve, between the mid and low points the Mid Load curve with the Light Load one. While the high-load correction is still fading to its settled level, only the high and low points are used (0x7863). Among the instructions (0x78B1) in the ROM with number 304.

## In the emulator

With its values raised by a quarter: injector time +245 % at cold lift off (cold drive) and -1 % at cold pull (cold drive); spark +0.5° at stall test (automatic drive); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Coolant Fuel Correction MAP Blend Points|P30-Coolant-Fuel-Correction-MAP-Blend-Points]].

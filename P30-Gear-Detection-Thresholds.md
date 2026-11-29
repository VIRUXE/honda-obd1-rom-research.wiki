**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x6403` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 4 words |
| Units | km/h per 1000 rpm (shown = stored x 256000 / 1875000) |
| How sure | High |

Values: 4 words, ascending: road speed km/h x crank period / 256 (about 7324 x km/h per rpm); upper limits of gears 1 to 4, above the last = gear 5. Values shown as stored. Shown as road speed per 1000 rpm: the stored word is km/h x crank period / 256, and rpm = 1875000 / period.

## In the code

3EB6..3ECB multiplies 0B4h by crank period 0ACh and counts the words it exceeds; 3ED4 stores gear number 1..5 in 24Fh (wiki 'Current gear'). eCtune GearRatioTable (4 words) agrees. Skipped (gear 1) on speed-sensor fault flags 217h.5/214h.0; automatic (216h.3) forces 5.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Gear Detection Thresholds|P28-Gear-Detection-Thresholds]].

**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x652D` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 4 words |
| Units | km/h per 1000 rpm (shown = stored x 256000 / 1875000) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 4 words, ascending: road speed km/h x crank period / 256 (about 7324 x km/h per rpm); upper limits of gears 1 to 4, above the last = gear 5. Carried from the table at 0x6403 of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown as road speed per 1000 rpm: the stored word is km/h x crank period / 256, and rpm = 1875000 / period.

## In the code

3EB6..3ECB multiplies 0B4h by crank period 0ACh and counts the words it exceeds; 3ED4 stores gear number 1..5 in 24Fh (wiki 'Current gear'). eCtune GearRatioTable (4 words) agrees. Skipped (gear 1) on speed-sensor fault flags 217h.5/214h.0; automatic (216h.3) forces 5.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Gear Detection Thresholds|P30-Gear-Detection-Thresholds]].

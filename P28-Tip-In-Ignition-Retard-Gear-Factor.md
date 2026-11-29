**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6DCF` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 5 bytes |
| Units | (shown = stored / 128) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: one byte per gear 1..5 (factor / 128: 0, 1.0, 0.8, 0.5, 0.25), then 3 unused FF bytes. Carried from the table at 0x6B13 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

3ED6 reads it with the gear index and stores 250h; 0DF3..0E03 multiplies the rpm curve tbl\_6ae7 (VCAL 0 on 236h) by 250h / 128 inside the tip-in retard block 0DA1..0E2E (manual only, warm, 5..120 km/h, 1000..4000 rpm). Matched mechanically to eCtune TpsRetardParamC.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Tip-In Ignition Retard Gear Factor|P30-Tip-In-Ignition-Retard-Gear-Factor]].

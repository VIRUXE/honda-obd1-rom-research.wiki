**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x6B13` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 5 bytes |
| Units | (shown = stored / 128) |
| How sure | High |

Values: one byte per gear 1..5 (factor / 128: 0, 1.0, 0.8, 0.5, 0.25), then 3 unused FF bytes.

## In the code

3ED6 reads it with the gear index and stores 250h; 0DF3..0E03 multiplies the rpm curve tbl\_6ae7 (VCAL 0 on 236h) by 250h / 128 inside the tip-in retard block 0DA1..0E2E (manual only, warm, 5..120 km/h, 1000..4000 rpm). Matched mechanically to eCtune TpsRetardParamC.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Tip-In Ignition Retard Gear Factor|P28-Tip-In-Ignition-Retard-Gear-Factor]].

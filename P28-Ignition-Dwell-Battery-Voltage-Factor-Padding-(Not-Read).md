**obd1-p28.xdf**, category [[P28 Unused Bytes|P28-Unused-Bytes]]. Address `0x6C9C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 2 bytes |
| Units | (shown = stored / 64) |
| How sure | High, carried from the P30 type |

Pairs after the battery factor table's end mark (a 00h breakpoint ends the lookup), repeating 00, D9h; the code does not read them. Values: dwell multiplier byte; 8 real pairs (FF..3F), the remaining 10 pairs are padding repeating 00,D9. Breakpoints: battery voltage (0C3h). Carried from the table at 0x69F6 of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's.

## In the code

3EDC..3EE2 VCAL 0 on 0C3h, stored in 24Bh; 0E8F..0E9A multiplies it by the rpm dwell curve tbl\_69e6 (24Ah) and stores the dwell word 24Ch. eCtune DwellBatteryTable follows DwellRpm2Table in the same order.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Ignition Dwell Battery Voltage Factor: Padding (Not Read)|P30-Ignition-Dwell-Battery-Voltage-Factor-Padding-(Not-Read)]].

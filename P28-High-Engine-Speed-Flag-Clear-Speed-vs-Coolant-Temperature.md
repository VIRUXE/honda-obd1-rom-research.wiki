**obd1-p28.xdf**, category [[P28 Other Tables|P28-Other-Tables]]. Address `0x68F5` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium, carried from the P30 type |

Values: pairs (temperature byte, low-cam rpm code): speed below which flag 21Ah.2 is cleared. Breakpoints: coolant temperature. Carried from the table at 0x670F of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

59CA/2BE0: VCAL 0 with 0C1h, low byte of 292h; 08F9..0903 uses it as the threshold while 21Ah.2 is set. 21Ah.2 gates the MAP handling at 094F and the deceleration valve opening at 2E78; 30DB also compares 236h with it to pick a decay table. Used when 21Ah.0 is set; 672Bh replaces it otherwise (59C5).

## In the emulator

With its values raised by a quarter: injector time -3 % at idle again; idle valve duty -0.7 points at idle again (second warm drive) and -0.6 points at idle brake (second warm drive) (and in 4 more legs).

The same table in the other firmware type: [[P30 High Engine Speed Flag Clear Speed vs Coolant Temperature|P30-High-Engine-Speed-Flag-Clear-Speed-vs-Coolant-Temperature]].

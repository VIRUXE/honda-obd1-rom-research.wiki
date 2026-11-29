**obd1-p30.xdf**, category [[P30 Other Tables|P30-Other-Tables]]. Address `0x670F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Values: pairs (temperature byte, low-cam rpm code): speed below which flag 21Ah.2 is cleared. Breakpoints: coolant temperature.

## In the code

59CA/2BE0: VCAL 0 with 0C1h, low byte of 292h; 08F9..0903 uses it as the threshold while 21Ah.2 is set. 21Ah.2 gates the MAP handling at 094F and the deceleration valve opening at 2E78; 30DB also compares 236h with it to pick a decay table. Used when 21Ah.0 is set; 672Bh replaces it otherwise (59C5).

## In the emulator

With its values raised by a quarter: injector time -3 % at idle again; idle valve duty -0.6 points at stop in gear (automatic drive) and -0.6 points at idle brake (second warm drive) (and in 4 more legs).

The same table in the other firmware type: [[P28 High Engine Speed Flag Clear Speed vs Coolant Temperature|P28-High-Engine-Speed-Flag-Clear-Speed-vs-Coolant-Temperature]].

**obd1-p28.xdf**, category [[P28 Other Tables|P28-Other-Tables]]. Address `0x6903` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium, carried from the P30 type |

Values: pairs (temperature byte, low-cam rpm code): speed above which flag 21Ah.2 is set. Breakpoints: coolant temperature. Carried from the table at 0x671D of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2BE4 adds 0Eh to the table pointer (670Fh + 0Eh), VCAL 0 with 0C1h at 2BEA, stored as the high byte 293h at 2BEE; 08FC..0903 uses it as the threshold while 21Ah.2 is clear. The placeholder 'part 2' is this second curve.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 High Engine Speed Flag Set Speed vs Coolant Temperature|P30-High-Engine-Speed-Flag-Set-Speed-vs-Coolant-Temperature]].

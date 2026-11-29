**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6D6C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Medium, carried from the P30 type |

Values: ignition advance, byte / 4 deg: 0 up to 1500 rpm, 04h at 2000, 0Ch (3 deg) from 2500. Breakpoints: engine speed, low-cam rpm code 236h, 6 points. Carried from the table at 0x6AC1 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

## In the code

0D08..0D31: when 21Dh.5 is set and rpm code is above 3Ah/40h (93h/97h when the barometric sample 0A4h &lt; DBh), MOV X1,#tbl\_6ac1 ; LB A,236h ; VCAL 0 ; STB A,23Eh, added unsigned at 0EF1. 21Dh.5 copies 11Dh.5, set at 1703/174F where the fuel routine leaves closed loop for the enrichment target (tables 744Ch/7514h); that reading of the flag is the inferred part. Placeholder input is right.

## In the emulator

With its values raised by a quarter: spark +0.7° at kick down (automatic drive) and +0.7° at full throttle.

The same table in the other firmware type: [[P30 Open-Loop Ignition Advance vs RPM|P30-Open-Loop-Ignition-Advance-vs-RPM]].

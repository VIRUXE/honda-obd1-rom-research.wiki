**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6911` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium, carried from the P30 type |

Values: engine speed, low-cam rpm code (92h cold to 4Dh hot, about 2560 to 1200 rpm); threshold used while flag 21Ah.2 is set. Breakpoints: coolant temperature. Carried from the table at 0x672B of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

59C5: X2 = table when 21Ah.0 is clear (cleared while cranking at 2AF5-2B00, set again at 2B23); 2BDE LB A,0C1h, VCAL 0 -&gt; low byte of 292h. 08F9-0903: 21Ah.2 = rpm code 236h above 292h low byte (set) or high byte (clear); the wiki describes 21Ah.2 as ECT v RPM, 1 = RPM above threshold. Also 1B4F, 30DB. tbl\_670f is the same pair for 21Ah.0 set.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Off-Idle Engine Speed vs Coolant, Lower (After Start)|P30-Off-Idle-Engine-Speed-vs-Coolant,-Lower-(After-Start)]].

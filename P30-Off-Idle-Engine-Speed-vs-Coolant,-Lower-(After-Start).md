**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x672B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Values: engine speed, low-cam rpm code (92h cold to 4Dh hot, about 2560 to 1200 rpm); threshold used while flag 21Ah.2 is set. Breakpoints: coolant temperature.

## In the code

59C5: X2 = table when 21Ah.0 is clear (cleared while cranking at 2AF5-2B00, set again at 2B23); 2BDE LB A,0C1h, VCAL 0 -&gt; low byte of 292h. 08F9-0903: 21Ah.2 = rpm code 236h above 292h low byte (set) or high byte (clear); the wiki describes 21Ah.2 as ECT v RPM, 1 = RPM above threshold. Also 1B4F, 30DB. tbl\_670f is the same pair for 21Ah.0 set.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Off-Idle Engine Speed vs Coolant, Lower (After Start)|P28-Off-Idle-Engine-Speed-vs-Coolant,-Lower-(After-Start)]].

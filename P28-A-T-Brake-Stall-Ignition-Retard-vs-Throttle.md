**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6DC3` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | ° (shown = stored / 4) |
| How sure | High, carried from the P30 type |

Values: ignition retard, byte / 4 deg: 0 at 00h, 15h at 26h, 2Ah at 33h, 40h (16 deg) at 4Dh, 0Ch at 9Ah, 0 at FFh. Breakpoints: throttle position (0B9h, high byte of the throttle sample), 6 points. Carried from the table at 0x6B07 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

0D55..0D79: automatic (216h.3), not in park/neutral (211h.5 clear), brake switch on (211h.4), vehicle stopped (21Ah.3 clear), coolant 0C1h &lt; 2Eh, rpm code above 5Ah/60h (222h.1) and throttle inside 24h/26h..9Ah/97h (222h.2): LB A,0B9h ; MOV X1,#tbl\_6b07 ; VCAL 0 ; STB A,23Ch, a retard term summed at 0EE5. Placeholder gave no input: it is throttle, not engine speed.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 A/T Brake Stall Ignition Retard vs Throttle|P30-A-T-Brake-Stall-Ignition-Retard-vs-Throttle]].

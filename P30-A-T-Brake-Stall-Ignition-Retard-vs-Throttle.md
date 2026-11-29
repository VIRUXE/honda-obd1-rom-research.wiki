**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x6B07` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | ° (shown = stored / 4) |
| How sure | High |

Values: ignition retard, byte / 4 deg: 0 at 00h, 15h at 26h, 2Ah at 33h, 40h (16 deg) at 4Dh, 0Ch at 9Ah, 0 at FFh. Breakpoints: throttle position (0B9h, high byte of the throttle sample), 6 points.

## In the code

0D55..0D79: automatic (216h.3), not in park/neutral (211h.5 clear), brake switch on (211h.4), vehicle stopped (21Ah.3 clear), coolant 0C1h &lt; 2Eh, rpm code above 5Ah/60h (222h.1) and throttle inside 24h/26h..9Ah/97h (222h.2): LB A,0B9h ; MOV X1,#tbl\_6b07 ; VCAL 0 ; STB A,23Ch, a retard term summed at 0EE5. Placeholder gave no input: it is throttle, not engine speed.

## In the emulator

With its values raised by a quarter: spark +14.0° at stall ramp (stall drive) and -2.6° at stall 30 (stall drive) (and in 1 more leg). The code read this table only in a stall test at part throttle.

The same table in the other firmware type: [[P28 A/T Brake Stall Ignition Retard vs Throttle|P28-A-T-Brake-Stall-Ignition-Retard-vs-Throttle]].

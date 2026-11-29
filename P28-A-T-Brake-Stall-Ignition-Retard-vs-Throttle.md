**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6DC3` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | ° (shown = stored / 4) |
| How sure | High |

Values: ignition retard, byte / 4 deg: 0 at 00h, 15h at 26h, 2Ah at 33h, 40h (16 deg) at 4Dh, 0Ch at 9Ah, 0 at FFh. Breakpoints: throttle position (0B9h, high byte of the throttle sample), 6 points. Named from the P30 type's table at 0x6B07; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

0DC7..0DED: automatic (216h.3), not in park/neutral (211h.5 clear), 2FEh.5 and 218h.6 clear (7953), 21Dh.4 clear, brake switch on (211h.4), coolant 0D9h &lt; 2Eh, 21Ah.2 clear (stopped), rpm code 238h above 5Ah/60h (222h.1) and throttle 0D1h inside 24h/26h..9Ah/97h (222h.2): LB A,0D1h ; MOV X1,#tbl\_6dc3 ; CAL 5839 ; STB A,23Eh. Read in a stall test at part throttle (cover-p28/drive-stall.txt); the full-throttle stall test of the automatic drive is outside the throttle window. Raising it retarded the spark at 30 % throttle.

## In the emulator

With its values raised by a quarter: spark +12.6° at stall ramp (stall drive) and -2.6° at stall 30 (stall drive) (and in 1 more leg). The code read this table only in a stall test at part throttle.

The same table in the other firmware type: [[P30 A/T Brake Stall Ignition Retard vs Throttle|P30-A-T-Brake-Stall-Ignition-Retard-vs-Throttle]].

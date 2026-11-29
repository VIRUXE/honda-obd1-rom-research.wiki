**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6B62` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 8 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 8 triplets (rpm code, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh), 0 = no deceleration opening. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x68CE of the P30 type, whose code this was read from (the tables were paired by order, bytes 96%); the RAM addresses named are that ROM's.

## In the code

2EAF selects it when 21Fh.1 is clear, with 236h as input (2EB2); same use as 68B6h (274h at 2EB5; 228h.6 at 2EB9 makes 3151 use it as the command).

## In the emulator

With its values raised by a quarter: idle valve duty +1.5 points at lift off (automatic drive) and +1.2 points at coast 2 (second warm drive) (and in 2 more legs).

The same table in the other firmware type: [[P30 Idle Valve Opening on Deceleration vs Speed (Low Cam)|P30-Idle-Valve-Opening-on-Deceleration-vs-Speed-(Low-Cam)]].

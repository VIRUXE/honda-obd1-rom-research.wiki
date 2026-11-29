**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x66BE` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 4 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | (shown = stored / 256) |
| How sure | Medium |

Values: 4 pairs (speed, factor byte): the ignition map value is multiplied by factor / 256 while the request is active; stock all FFh (no reduction). Breakpoints: road speed km/h (0CCh). Note: used only with an automatic gearbox controller that signals shifts on the D4 and D3 lines (latch 4700h bits 7 and 6), which 0x5D0E..0x5D1C sample into 258h; 0x2BCA accepts a state only when four samples agree (00h, FFh, AAh = D3 grounded alone, 55h = D4 grounded alone). The sequence: both lines released arms it (22Ch.4), D3 alone sets the ignition factor 247h from this table by road speed and the recovery step 2ACh, both grounded recovers the factor step by step, D4 alone keeps it armed; timer 2CAh ends it about 2.6 s after arming. It needs bit 7 of the option byte at 0x7BA6 (00 here), which also switches off the ECU's own lock-up control, and the arming test (22Ch.5 and coolant at 0x2BEE..0x2BF7, 0x2C26) is closed in this ROM's code. In the emulator (hondaecu-cli `shift` drive setting), with the option on and that test opened, the table was read in every shift; with its factors at 80h the spark came about 17 degrees later during the shift.

## In the code

2C51..2C5F: LB A,0CCh ; MOV X1,#tbl\_66be ; CAL 5839 (pair lookup) ; r2 -&gt; 247h (2C91); 0BB6..0BBC multiply the 2-D ignition map result by 247h and keep the high byte when 247h is not 0. The block 2BBF..2C91 runs only with 227h.0 (automatic 216h.3 and the option byte at 7BA6h, 00 in stock, 7B45..7B4F) and follows two input lines, latch 4700h bits 7 and 6 (5D0E..5D1C into 258h, then 22Ch.2 and 22Ch.0): the tables are read when line 6 is active and line 7 is not, after a pass with neither (22Ch.4, 2C6A..2C76). On the board hondaecu-cli models those two bits are the A/T selector's D4 and D3 inputs (its CPU\_CORE.md, sheet 2); the emulator never selects D3, so the tables were not reached. It also drives P0.4 (2C7F). Torque reduction is my reading of an ignition factor started and ended by those lines.

## In the emulator

With its values raised by a quarter: spark -2.3° at shift 3-4 (A/T shift set-up drive) and -2.3° at shift 2-3 (A/T shift set-up drive) (and in 1 more leg). The code read this table only with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

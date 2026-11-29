**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x66BE` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 4 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | (shown = stored / 256) |
| How sure | Medium |

Values: 4 pairs (speed, factor byte): the ignition map value is multiplied by factor / 256 while the request is active; stock all FFh (no reduction). Breakpoints: road speed km/h (0CCh). Note: not reached in the emulator. Besides an automatic, the block needs bit 7 of the option byte at 0x7BA6 (00 in this ROM) and a pattern on latch 4700h bits 7 and 6 that 0x5D0E..0x5D1C shift into 258h, where 0x2BCA accepts only 00h, FFh, AAh or 55h: AAh and 55h are a line that changes on every sample, a pulsed signal such as an automatic gearbox controller would send, not a selector held in one position. With the option on and the selector held in D3 or D4, the code did not read the table.

## In the code

2C51..2C5F: LB A,0CCh ; MOV X1,#tbl\_66be ; CAL 5839 (pair lookup) ; r2 -&gt; 247h (2C91); 0BB6..0BBC multiply the 2-D ignition map result by 247h and keep the high byte when 247h is not 0. The block 2BBF..2C91 runs only with 227h.0 (automatic 216h.3 and the option byte at 7BA6h, 00 in stock, 7B45..7B4F) and follows two input lines, latch 4700h bits 7 and 6 (5D0E..5D1C into 258h, then 22Ch.2 and 22Ch.0): the tables are read when line 6 is active and line 7 is not, after a pass with neither (22Ch.4, 2C6A..2C76). On the board hondaecu-cli models those two bits are the A/T selector's D4 and D3 inputs (its CPU\_CORE.md, sheet 2); the emulator never selects D3, so the tables were not reached. It also drives P0.4 (2C7F). Torque reduction is my reading of an ignition factor started and ended by those lines.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 26 configurations tried.

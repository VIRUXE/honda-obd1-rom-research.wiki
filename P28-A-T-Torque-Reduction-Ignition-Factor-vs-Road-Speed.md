**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x66BE` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 4 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | (shown = stored / 256) |
| How sure | Medium |

Values: 4 pairs (speed, factor byte): the ignition map value is multiplied by factor / 256 while the request is active; stock all FFh (no reduction). Breakpoints: road speed km/h (0CCh).

## In the code

2C57..2C5F: LB A,0CCh ; MOV X1,#66BEh ; CAL 5839 (pair lookup) ; r2 -&gt; 247h (2C91); 0BB6..0BBC multiply the 2-D ignition map result by 247h and keep the high byte when 247h is not 0. The block 2BBF..2C91 runs only with 227h.0 (automatic 216h.3 and the option byte at 7BA6h, 00 in stock, 7B45..7B4F) and follows two input lines read from the latch at 4700h bits 7 and 6 (5D0E..5D1C into 258h, then 22Ch.0/22Ch.2); it also drives P0.4 (2C7F). Who sends the request is not shown; torque reduction is my reading of an ignition cut asked for from outside. Placeholder shape is wrong: it is a curve by road speed.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x66C6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 4 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | as stored |
| How sure | Medium |

Values: 4 pairs (speed, step byte): amount added to the ignition factor 247h on each pass after the request ends, until it overflows and the reduction stops; stock all FFh (ends at once). Breakpoints: road speed km/h (0CCh). Values shown as stored. Note: not reached in the emulator. Besides an automatic, the block needs bit 7 of the option byte at 0x7BA6 (00 in this ROM) and a pattern on latch 4700h bits 7 and 6 that 0x5D0E..0x5D1C shift into 258h, where 0x2BCA accepts only 00h, FFh, AAh or 55h: AAh and 55h are a line that changes on every sample, a pulsed signal such as an automatic gearbox controller would send, not a selector held in one position. With the option on and the selector held in D3 or D4, the code did not read the table.

## In the code

2C60..2C68: LB A,0CCh ; MOV X1,#tbl\_66c6 ; CAL 5839 ; STB A,2ACh (2C79). 2C3F..2C46: LB A,2ACh ; ADDB A,247h, on carry 22Ch.4 is cleared (2C4C), else the sum is the new 247h. Same gating and same input lines as 66BEh (latch 4700h bits 7 and 6, the D4 and D3 inputs on the modelled board); not reached in the emulator. In the listing 2ACh is also written by the lock-up code at 37F1.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 26 configurations tried.

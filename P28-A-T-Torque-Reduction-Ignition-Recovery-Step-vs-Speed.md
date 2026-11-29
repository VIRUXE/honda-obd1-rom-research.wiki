**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x66C6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 4 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | as stored |
| How sure | Medium |

Values: 4 pairs (speed, step byte): amount added to the ignition factor 247h on each pass after the request ends, until it overflows and the reduction stops; stock all FFh (ends at once). Breakpoints: road speed km/h (0CCh). Values shown as stored. Note: used only with an automatic gearbox controller that signals shifts on the D4 and D3 lines (latch 4700h bits 7 and 6), which 0x5D0E..0x5D1C sample into 258h; 0x2BCA accepts a state only when four samples agree (00h, FFh, AAh = D3 grounded alone, 55h = D4 grounded alone). The sequence: both lines released arms it (22Ch.4), D3 alone sets the ignition factor 247h from this table by road speed and the recovery step 2ACh, both grounded recovers the factor step by step, D4 alone keeps it armed; timer 2CAh ends it about 2.6 s after arming. It needs bit 7 of the option byte at 0x7BA6 (00 here), which also switches off the ECU's own lock-up control, and the arming test (22Ch.5 and coolant at 0x2BEE..0x2BF7, 0x2C26) is closed in this ROM's code. In the emulator (hondaecu-cli `shift` drive setting), with the option on and that test opened, the table was read in every shift; with its factors at 80h the spark came about 17 degrees later during the shift.

## In the code

2C60..2C68: LB A,0CCh ; MOV X1,#tbl\_66c6 ; CAL 5839 ; STB A,2ACh (2C79). 2C3F..2C46: LB A,2ACh ; ADDB A,247h, on carry 22Ch.4 is cleared (2C4C), else the sum is the new 247h. Same gating and same input lines as 66BEh (latch 4700h bits 7 and 6, the D4 and D3 inputs on the modelled board); not reached in the emulator. In the listing 2ACh is also written by the lock-up code at 37F1.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and A/T shift set-up drives. The code read this table only with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6B3B` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: 5 triplets (rpm code, little-endian word): lowest value of the dashpot opening word 26Ch. Stock 0B00h above C0h, 0900h at 80h, 0600h from 60h down. Breakpoints: engine speed (low-cam rpm code 238h).

## In the code

32F6..32F9: JBR 211h.2 ; MOV X1,#6B3Bh replaces 6B2Ch when the A/C switch input 211h.2 is on; same use (VCAL 0 at 32FE, 26Ch at 3309).

## In the emulator

With its values raised by a quarter: idle valve duty +0.7 points at cruise ac (A/C drive). The code read this table only with the A/C on through a lift-off and back to idle.

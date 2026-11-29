**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6B2C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: 5 triplets (rpm code, little-endian word): lowest value of the dashpot opening word 26Ch while the throttle is open. Stock 0A00h above C0h, 0800h at 80h, 0500h from 60h down. Breakpoints: engine speed (low-cam rpm code 238h).

## In the code

32E9..3303: manual only (216h.3 clear), with 21Ah.2 (high engine speed flag) and 218h.2 set: MOV X1,#6B2Ch ; LB A,238h ; VCAL 0 ; the dashpot value is raised to the curve (CMP A,er3 ; L A,er3), then capped by the maximum from 6B1Dh (3304) and stored in 26Ch (3309). Used with the A/C switch 211h.2 off. Not in the P30 type's data area. Placeholder input is right.

## In the emulator

With its values raised by a quarter: idle valve duty +0.8 points at steady load (second warm drive) and +0.8 points at cold pull (cold drive) (and in 9 more legs).

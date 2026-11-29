**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x66C6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 4 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | per 10.24 ms (shown = stored / 256) |
| How sure | Medium |

Values: 4 pairs (speed, step byte): amount added to the ignition factor 247h on each pass after the request ends, until it overflows and the reduction stops; stock all FFh (ends at once). Breakpoints: road speed km/h (0CCh). Values shown as stored. Added to the torque reduction ignition factor by the 10.24 ms task.

## In the code

2C60..2C65: LB A,0CCh ; MOV X1,#66C6h ; CAL 5839 ; STB A,2ACh (2C79). 2C3F..2C46: LB A,2ACh ; ADDB A,247h, on carry 22Ch.4 is cleared (2C4C), else the sum is the new 247h. Same gating as 66BEh (227h.0). In the listing 2ACh is also written by the lock-up code at 37F1.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

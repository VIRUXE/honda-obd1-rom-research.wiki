**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6DA5` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: 6 pairs (throttle byte, factor byte): factor / 128 scales the tip-in retard 239h. Stock 80h (1.0) from A0h up, 60h at 67h, 40h at 4Dh, 0 from 40h down. Breakpoints: throttle position (0D1h).

## In the code

0F8A..0FA0: when 220h.1 is set (retard running, 0ED5), LB A,0D1h ; MOV X1,#6DA5h ; CAL 5839 ; MOVB r0,239h ; MULB ; SLL ; high byte into r6 (er3), the start of the retard sum that 0FA3..0FAF add to. The P30 type keeps this curve in its code area (5B34h). Placeholder gives no input; it is throttle position.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Tip-In Ignition Retard Throttle Factor|P30-Tip-In-Ignition-Retard-Throttle-Factor]].

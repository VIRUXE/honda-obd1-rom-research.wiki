**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x69FE` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | % per ms (shown = stored x 100 / 16383 / 0.032) |
| How sure | High |

Values: 7 pairs (temperature byte, gain byte): valve opening per count of crank period increase 0C8h, result limited to 2000h. Stock 0Ah cold to 02h hot. Breakpoints: coolant temperature (0D9h). Values shown as stored. Shown in percent of the idle valve range per millisecond of rise of the revolution time: valve counts (3FFFh = 100 %) per period count of 32 us.

## In the code

Same table as the P30 type's 67A0h (the hint said 6792h; the code says otherwise). 3315 MOV X2,#69FEh, kept when 21Bh.0 is clear (A/C clutch off); 334E..335C: MOV X1,X2 ; LB A,0D9h ; CAL 5839 ; r0 x 0C8h (MUL), clamped to 2000h, after the drop-rate test against 69DBh at 3334..333D.

## In the emulator

With its values raised by a quarter: idle valve duty +2.2 points at idle neutral 2 (automatic drive).

The same table in the other firmware type: [[P30 Idle Speed Drop Catch Gain vs Coolant Temperature|P30-Idle-Speed-Drop-Catch-Gain-vs-Coolant-Temperature]].

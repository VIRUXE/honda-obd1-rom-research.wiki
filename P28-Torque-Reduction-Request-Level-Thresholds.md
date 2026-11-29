**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x66EA` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 7 x 4 bytes |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium |

Row 0 only switches the level-1 retard to its second curve (flag 0B8h.6, 0x1175); the level rises by one for each later row the request exceeds, to 7 at most (0x1184 to 0x11A2). Values: 7 rows of 4 bytes: thresholds for the analog request 0D7h (ADCR5H). Row 0 only sets flag 0B8h.6 (the second retard curves 675Eh/678Ah) and leaves the level at 1; each later row exceeded adds one: rows 0 and 1 give level 2, up to row 6 for level 7. Column = 0, +2 when 131h.6 is set (rpm code 133h above an inline limit), +1 when 131h.7 is set (MAP 132h above an inline limit). Stock all FFh. Values shown as stored. Shown as the voltage of the torque reduction request input 0D7h (A/D channel 5, top eight bits of 5 V).

## In the code

1152..11A2: r0 = column, ADD A,#66EAh ; MOV DP,A ; LB A,0D7h ; CMPCB A,[DP] ; ADD DP,#4 repeated up to 7 rows with r1 counting; above row 0 sets 0B8h.6 (1175), rows 2 on need 11Ah.3 and 11Ah.7 clear, row 4 is skipped by the coolant test at 1199. The level goes to 19Ch (11F9) and selects the cylinder pattern 67B6h (1211) and the retard curves 6706h/675Eh. The P30 type keeps these thresholds in its code area (584Dh). The inline CMPB 0D7h,#FFh at 115F makes the table unreachable in stock.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm, torque reduction set-up with the P4.6 check bypassed and torque reduction level-2 set-up with the P4.6 check bypassed drives. The code read this table only with torque reduction requested and the P4.6 check bypassed in the code, with torque reduction requested at level 2 and the P4.6 check bypassed, with the second retard curve chosen and the P4.6 check bypassed, with the P4.6 check bypassed and a knock retard above 7Fh, with the second retard curve, the P4.6 check bypassed and a knock retard above 7Fh.

The same table in the other firmware type: [[P30 Torque Reduction Request Level Thresholds|P30-Torque-Reduction-Request-Level-Thresholds]].

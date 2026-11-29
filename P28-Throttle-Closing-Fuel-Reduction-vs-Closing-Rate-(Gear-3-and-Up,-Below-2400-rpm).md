**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6388` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + word (breakpoints: throttle fall per firing, V per firing) |
| Units | x (shown = stored / 256) |
| How sure | High, carried from the P30 type |

The entry for low-cam rpm code under 8Dh in gear 3 and up (0x143C to 0x1454: the table address less 0Ch, plus 6 below gear 3). Values: 4 entries of 6 bytes (VCAL 3 two-point: rate high, word at high, rate low, word at low). Low byte of the result = fuel factor / 256, 00 (from word 0100h) = no reduction. Entry 0: gear 3 and up, rpm code below 8Dh; 1: gear 1-2, below 8Dh; 2: gear 3 and up, 8Dh and above; 3: gear 1-2, 8Dh and above. Breakpoints: throttle closing rate (TPS change 0BDh/0BEh). Carried from the table at 0x627B of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

1346-1365 needs rpm code 12Dh &gt;= 66h, closing flag 124h.1 and 11Bh.3, picks the entry by current gear 24Fh (&lt; 3 adds 6) and rpm (&gt;= 8Dh adds 12); VCAL 3 at 136A, low byte to 155h at 13BA, which multiplies the correction factor at 1D13-1D1C and recovers by 3 per pass at 1373. The base ROM of eCtune reads its tip-out table the same way at 1357-136F.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, Below 2400 rpm)|P30-Throttle-Closing-Fuel-Reduction-vs-Closing-Rate-(Gear-3-and-Up,-Below-2400-rpm)]].

**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x6A79` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 4 points of breakpoint byte + word (breakpoints: as stored) |
| Units | ° (shown = stored / 4) |
| How sure | High |

Values: ignition advance, byte / 4 deg, limited to 8 (2 deg) by the code: 0 at error 0, 0Ch at 0136h, 0 from 0200h up. Breakpoints: idle speed error 0B2h: crank period word, actual 0ACh minus target period 258h, limited to 0300h; 4 points of (word x, word y).

## In the code

0BA0..0BB4: X1 = tbl\_6a79 when 21Ah.5 is clear (engine slower than the target idle period 258h) ; CAL 4efe ; min(r6,8) ; stored unnegated in 240h and added at 0EFA. eCtune IdleIgnCorrectionTable (6AECh in its ROM) is read at the same point.

## In the emulator

With its values raised by a quarter: spark +0.4° at tepid idle (cold drive); dwell -1 % at tepid idle (cold drive).

The same table in the other firmware type: [[P28 Idle Ignition Correction vs Speed Error (Below Target)|P28-Idle-Ignition-Correction-vs-Speed-Error-(Below-Target)]].

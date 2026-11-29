**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6CFC` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 4 x 2 words |
| Units | per column: Speed error (µs per rev): µs per rev; Correction (degrees): ° |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: ignition advance, byte / 4 deg, limited to 8 (2 deg) by the code: 0 at error 0, 0Ch at 0136h, 0 from 0200h up. Breakpoints: idle speed error 0B2h: crank period word, actual 0ACh minus target period 258h, limited to 0300h; 4 points of (word x, word y). Carried from the table at 0x6A79 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

0BA0..0BB4: X1 = tbl\_6a79 when 21Ah.5 is clear (engine slower than the target idle period 258h) ; CAL 4efe ; min(r6,8) ; stored unnegated in 240h and added at 0EFA. eCtune IdleIgnCorrectionTable (6AECh in its ROM) is read at the same point.

## In the emulator

With its values raised by a quarter: spark +0.5° at stall test (automatic drive) and +0.4° at tepid idle (cold drive); dwell -1 % at tepid idle (cold drive).

The same table in the other firmware type: [[P30 Idle Ignition Correction vs Speed Error (Below Target)|P30-Idle-Ignition-Correction-vs-Speed-Error-(Below-Target)]].

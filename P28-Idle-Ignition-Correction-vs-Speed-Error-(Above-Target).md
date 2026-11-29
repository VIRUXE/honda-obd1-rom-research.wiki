**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6D0C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 4 x 2 words |
| Units | per column: Speed error (µs per rev): µs per rev; Correction (degrees): ° |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: ignition retard, byte / 4 deg, limited to 8 (2 deg) by the code: 0 at error 0, 0Ch at 0100h, 0 from 0200h up. Breakpoints: idle speed error 0B2h: crank period word, target period 258h minus actual 0ACh, limited to 0300h; 4 points of (word x, word y). Carried from the table at 0x6A89 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

0B8F..0BB4: with coolant 0C1h &lt; 5Ch, idle flag 218h.0 set and SCS off, L A,0B2h ; X1 = tbl\_6a89 when 21Ah.5 is set (0ACh &lt; 258h, engine faster than target, 09AB..09AF) ; CAL 4efe ; min(r6,8) ; VCAL 7 negates ; STB A,240h, a signed term of the ignition sum (0EFA). Same routine and table shape as eCtune IdleIgnCorrectionTable (its 6AFCh/6AECh pair at 0B80..0B97 of base273).

## In the emulator

With its values raised by a quarter: spark -1.2° at low battery and -1.2° at idle brake (second warm drive) (and in 7 more legs).

The same table in the other firmware type: [[P30 Idle Ignition Correction vs Speed Error (Above Target)|P30-Idle-Ignition-Correction-vs-Speed-Error-(Above-Target)]].

**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x62F8` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + word (breakpoints: as stored) |
| Units | (shown = stored / 1024) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

## In the code

1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

## In the emulator

With its values raised by a quarter: injector time +248 % at cold lift off (cold drive) and +4 % at cold cruise (cold drive); fuel cut stop 3802 resume 2519 became stop 3897 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Acceleration Enrichment vs Throttle Opening Rate (Pulling Away)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Pulling-Away)]].

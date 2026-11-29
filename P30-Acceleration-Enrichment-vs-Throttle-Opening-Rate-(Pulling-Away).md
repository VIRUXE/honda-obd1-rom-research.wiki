**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x61EB` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + word (breakpoints: as stored) |
| Units | (shown = stored / 1024) |
| How sure | High |

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

## In the code

1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

## In the emulator

With its values raised by a quarter: injector time +5 % at cold cruise (cold drive); idle valve duty +4.4 points at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Acceleration Enrichment vs Throttle Opening Rate (Pulling Away)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Pulling-Away)]].

**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x618F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 4 words |
| Units | per firing (shown = stored / 2097152) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 4 little-endian 8.8 fixed-point words, same layout as the manual table. Carried from the table at 0x6097 of the P30 type, whose code this was read from (the tables were paired by code 4, order); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

1519 selects it when 116h.3 (automatic) is set and input flag 111h.5 is set; used by 1522-1552 exactly as the manual table. That 111h.5 set means park/neutral comes from the pgmfi.org wiki (A/T gear position input), not from this code. Identical to the manual table in stock.

## In the emulator

With its values raised by a quarter: injector time -1 % at after start (automatic drive) and -1 % at idle neutral (automatic drive). The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start, with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

The same table in the other firmware type: [[P30 After-Start Enrichment Decay Rates (Auto, Park/Neutral)|P30-After-Start-Enrichment-Decay-Rates-(Auto,-Park-Neutral)]].

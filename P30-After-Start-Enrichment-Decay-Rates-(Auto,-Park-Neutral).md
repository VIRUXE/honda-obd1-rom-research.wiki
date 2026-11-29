**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6097` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 4 words |
| Units | per firing (shown = stored / 2097152) |
| How sure | Medium |

Values: 4 little-endian 8.8 fixed-point words, same layout as the manual table. Values shown as stored. Shown as the step taken off the after-start factor on each firing, as in the manual table.

## In the code

1519 selects it when 116h.3 (automatic) is set and input flag 111h.5 is set; used by 1522-1552 exactly as the manual table. That 111h.5 set means park/neutral comes from the pgmfi.org wiki (A/T gear position input), not from this code. Identical to the manual table in stock.

## In the emulator

With its values raised by a quarter: injector time -1 % at after start (automatic drive) and -1 % at idle neutral (automatic drive). The code read this table only with the automatic gearbox, with EGR switched on and its thresholds in the code opened, with the EGR test command forced, in a stall test at part throttle.

The same table in the other firmware type: [[P28 After-Start Enrichment Decay Rates (Auto, Park/Neutral)|P28-After-Start-Enrichment-Decay-Rates-(Auto,-Park-Neutral)]].

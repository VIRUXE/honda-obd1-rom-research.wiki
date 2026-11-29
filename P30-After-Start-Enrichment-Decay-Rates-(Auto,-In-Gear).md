**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x609F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 4 words |
| Units | per firing (shown = stored / 2097152) |
| How sure | Medium |

Values: 4 little-endian 8.8 fixed-point words, same layout as the manual table. Values shown as stored. Shown as the step taken off the after-start factor on each firing, as in the manual table.

## In the code

151F selects it when 116h.3 (automatic) is set and input flag 111h.5 is clear; used by 1522-1552 exactly as the manual table. The meaning of 111h.5 (gear position input) is taken from the pgmfi.org wiki.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in a stall test at part throttle.

The same table in the other firmware type: [[P28 After-Start Enrichment Decay Rates (Auto, In Gear)|P28-After-Start-Enrichment-Decay-Rates-(Auto,-In-Gear)]].

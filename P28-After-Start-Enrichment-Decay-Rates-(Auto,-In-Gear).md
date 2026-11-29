**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6197` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 4 words |
| Units | per firing (shown = stored / 2097152) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 4 little-endian 8.8 fixed-point words, same layout as the manual table. Carried from the table at 0x609F of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

151F selects it when 116h.3 (automatic) is set and input flag 111h.5 is clear; used by 1522-1552 exactly as the manual table. The meaning of 111h.5 (gear position input) is taken from the pgmfi.org wiki.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 After-Start Enrichment Decay Rates (Auto, In Gear)|P30-After-Start-Enrichment-Decay-Rates-(Auto,-In-Gear)]].

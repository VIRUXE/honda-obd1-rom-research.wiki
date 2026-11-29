**obd1-p28.xdf**, category [[P28 Closed Loop|P28-Closed-Loop]]. Address `0x61B7` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 3 x 2 words |
| Units | of the gap per step (shown = stored / 65536) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 6 little-endian words: gain applied to (short-term correction - stored trim) when updating a long-term trim cell. Pairs for the cells at RAM 300h (idle), 304h (off idle) and 308h (just after idle); first word of each pair for cold coolant, second for coolant code below 2Eh (hot). Stock 0001h cold, 0100h/0200h/0400h hot. Carried from the table at 0x60BC of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. The fraction of the difference between the short-term correction and the stored cell that is added to the cell on each learning step (closed-loop integral steps only).

## In the code

1C28-1C53 choose the cell (X1 = 300h/304h/308h by idle flag 118h.0 and timer 18Eh) and add 2 when coolant 0C1h &lt; 2Eh; 1C55 reads the word, CAL 4F51 at 1C5F multiplies it with the difference to the cell and CAL 50D5 at 1C62 stores the cell limited to 7133h..9862h. The cell roles are read from the flags, not confirmed.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Long Term Fuel Trim Learning Rates|P30-Long-Term-Fuel-Trim-Learning-Rates]].

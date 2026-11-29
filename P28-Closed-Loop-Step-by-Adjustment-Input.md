**obd1-p28.xdf**, category [[P28 Closed Loop|P28-Closed-Loop]]. Address `0x64CD` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 4 x 6 words |
| Units | % (shown = stored / 327.68) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: two 12-word sets (the first when 216h.0 is set, the second, at +18h, when clear); in each, words 0..5 indexed by input / 48 and words 6..11 by the folded remainder; step added to the feedback word, / 32768 (0400h = 3.1 %). Carried from the table at 0x63A3 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

## In the code

40CF..4144: analog input 3CBh split by DIVB 30h; the two words go to 166h and 168h. 1BEB..1BF5 adds 168h (166h when MAP 12Ch is below 64h) to the oxygen feedback er1 (stored in 148h at 1C68) on the timed step at 1BA9 when MAP is under AEh/A3h. Manual: 216h.3 clear (411F). Which hardware input 3CBh is, is not established.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Closed Loop Step by Adjustment Input|P30-Closed-Loop-Step-by-Adjustment-Input]].

**obd1-p28.xdf**, category [[P28 Outputs|P28-Outputs]]. Address `0x6535` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 5 bytes |
| Units | (shown = stored / 128) |
| How sure | Low, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 5 bytes, factor = byte / 128, indexed by (analog sample 3C4h + 1Fh) / 64, with index 4 when that sum overflows. Stock FFh x4, 80h. Carried from the table at 0x6417 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2190-21A3 build the index from the multiplexed analog sample 3C4h and read the byte; 21A8-21B1 multiply it with the EGR lift target from map 75DC plus trim 2F1h (2158-218F) and 21B7 stores the command 2F3h. Runs only with the EGR option 116h.7 (off in stock). Which sensor 3C4h is was not found; it is read nowhere else.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 EGR Command Scaling by Analog Input|P30-EGR-Command-Scaling-by-Analog-Input]].

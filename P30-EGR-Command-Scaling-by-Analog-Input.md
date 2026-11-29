**obd1-p30.xdf**, category [[P30 Outputs|P30-Outputs]]. Address `0x6417` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 5 bytes |
| Units | (shown = stored / 128) |
| How sure | Low |

Values: 5 bytes, factor = byte / 128, indexed by (analog sample 3C4h + 1Fh) / 64, with index 4 when that sum overflows. Stock FFh x4, 80h.

## In the code

2190-21A3 build the index from the multiplexed analog sample 3C4h and read the byte; 21A8-21B1 multiply it with the EGR lift target from map 75DC plus trim 2F1h (2158-218F) and 21B7 stores the command 2F3h. Runs only with the EGR option 116h.7 (off in stock). Which sensor 3C4h is was not found; it is read nowhere else.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and EGR set-up drives. The code read this table only with EGR switched on and its thresholds in the code opened.

The same table in the other firmware type: [[P28 EGR Command Scaling by Analog Input|P28-EGR-Command-Scaling-by-Analog-Input]].

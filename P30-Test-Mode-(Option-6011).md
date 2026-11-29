**obd1-p30.xdf**, category [[P30 Switches|P30-Switches]]. Address `0x6011` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Leave off unless you know what it does. Ticked, the ROM ignores a wrong checksum and takes its configuration from the Debug Mode switches (6012 to 601B) and not from the straps on the board (0x55C5 to 0x56A0, 0x76CA); the same byte is read in four more places whose effect was not worked out.

## In the emulator

With the switch the other way: injector time +6 % at lift off (automatic drive) and +1 % at stop in gear (automatic drive); spark +3.4° at idle in gear (automatic drive) and +1.6° at idle neutral 2 (automatic drive) (and in 1 more leg); idle valve duty -2.7 points at stall test (automatic drive) and -2.7 points at stop in gear (automatic drive) (and in 9 more legs); 2 more kinds of output changed.

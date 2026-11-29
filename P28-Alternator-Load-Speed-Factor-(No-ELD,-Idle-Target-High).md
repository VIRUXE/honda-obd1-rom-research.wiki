**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A4A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0E1h. Breakpoints: engine speed (low-cam rpm code). Named from the P30 type's table at 0x67DE; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

30E5..30E8: replaces the ELD set when 217h.6 is clear (30E2) and 25Ch is below 964h; same use as 6A3Eh (30F6..310B). Read in the no-ELD set-up from the cranking on; raising it raised the idle valve duty in most legs.

## In the emulator

With its values raised by a quarter: idle valve duty +0.7 points at idle (no-ELD set-up drive) and +0.6 points at load (no-ELD set-up drive) (and in 6 more legs). The code read this table only without an electrical load detector.

The same table in the other firmware type: [[P30 Alternator Load Speed Factor (No ELD, Idle Target High)|P30-Alternator-Load-Speed-Factor-(No-ELD,-Idle-Target-High)]].

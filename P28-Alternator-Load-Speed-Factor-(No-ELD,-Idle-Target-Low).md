**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A3E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0E1h. Breakpoints: engine speed (low-cam rpm code). Named from the P30 type's table at 0x67D2; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

30E2..30F3: with the ELD flag 217h.6 clear, X1 = tbl\_6a4a / X2 = tbl\_6a9e, replaced by tbl\_6a3e / tbl\_6a8c when the idle target period 25Ch is 964h or more (target 780 rpm or less); 30F6..310B: LB A,238h ; CAL 5839 ; times 0E1h /128 ; VCAL 0 on X2. Read in the no-ELD set-up (cover-p28/noeld.bin) from the cruise on; raising it raised the idle valve duty when back at idle.

## In the emulator

With its values raised by a quarter: idle valve duty +1.0 points at low battery (no-ELD set-up drive) and +0.9 points at idle again (no-ELD set-up drive) (and in 1 more leg). The code read this table only without an electrical load detector.

The same table in the other firmware type: [[P30 Alternator Load Speed Factor (No ELD, Idle Target Low)|P30-Alternator-Load-Speed-Factor-(No-ELD,-Idle-Target-Low)]].

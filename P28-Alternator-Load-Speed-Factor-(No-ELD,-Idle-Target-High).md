**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A4A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High, carried from the P30 type |

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x67DE of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

## In the code

2C12: replaces the ELD set when 217h.6 is clear (2C0F) and 258h is below 964h; same use as 67C6h (2C25, 2C29). Stock bytes equal 67C6h.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Alternator Load Speed Factor (No ELD, Idle Target High)|P30-Alternator-Load-Speed-Factor-(No-ELD,-Idle-Target-High)]].

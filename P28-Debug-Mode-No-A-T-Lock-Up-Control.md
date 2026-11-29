**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6103` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium, carried from the P30 type |

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 227h.2; with 6011 = 0 the flag is bit 6 of strap input 3BFh. Carried from the table at 0x6019 of the P30 type, whose code this was read from (the tables were paired by code 6, order); the RAM addresses named are that ROM's.

## In the code

5666 -&gt; 566F MB 227h.2,C. 227h.2 set skips, on automatics (216h.3), the 09Eh.3 branch to 31DB (26B8), the lock-up feedback check 99h.6 (3C8F) and the lock-up solenoid B routine and its fault 9Ch.7 (3CA9); CHECK.md lists the same gate.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Debug Mode: No A/T Lock-Up Control|P30-Debug-Mode-No-A-T-Lock-Up-Control]].

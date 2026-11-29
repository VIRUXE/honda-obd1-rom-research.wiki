**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6F24` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 49 x 1 bytes |
| Units | as stored |
| How sure | High, carried from the P30 type |

Rows are the internal fault indexes, each named by the code number this ROM stores for it at 0x6F55 (the factory values; changing that table renames nothing here). Code names are the usual Honda OBD1 ones; code 24 is the knock board's heartbeat, as read from this firmware. Values: 49 bytes, one per fault index (index 0 unused); countdown ticks a fault bit must persist before it is stored, FFh on unused indexes; the fault code table 6C99h follows. Carried from the table at 0x6C68 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 98%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

49D3: LCB A,tbl\_6c68[ACC] with ACC = fault index r7 (bit number in 98h..9Bh + 1, loop 49A5-49BF), stored to the debounce timer [DP] = 2C1h; when the timer runs out (49CA) the fault is taken at 4A39. Emulator notes (CPU\_CORE.md, CHECK.md) describe the same table.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Fault Confirmation Delay per Fault Index|P30-Fault-Confirmation-Delay-per-Fault-Index]].

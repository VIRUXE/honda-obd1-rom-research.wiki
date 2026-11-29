**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6C68` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 49 x 1 bytes |
| Units | as stored |
| How sure | High |

Rows are the internal fault indexes, each named by the code number this ROM stores for it at 0x6C99 (the factory values; changing that table renames nothing here). Code names are the usual Honda OBD1 ones; code 24 is the knock board's heartbeat, as read from this firmware. Values: 49 bytes, one per fault index (index 0 unused); countdown ticks a fault bit must persist before it is stored, FFh on unused indexes; the fault code table 6C99h follows. Values shown as stored.

## In the code

49D3: LCB A,tbl\_6c68[ACC] with ACC = fault index r7 (bit number in 98h..9Bh + 1, loop 49A5-49BF), stored to the debounce timer [DP] = 2C1h; when the timer runs out (49CA) the fault is taken at 4A39. Emulator notes (CPU\_CORE.md, CHECK.md) describe the same table.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Fault Confirmation Delay per Fault Index|P28-Fault-Confirmation-Delay-per-Fault-Index]].

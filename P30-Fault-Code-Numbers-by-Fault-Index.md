**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6C99` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 49 x 1 bytes |
| Units | as stored |
| How sure | High |

Rows are the internal fault indexes, each named by the code number this ROM stores for it at 0x6C99 (the factory values; changing that table renames nothing here). Code names are the usual Honda OBD1 ones; code 24 is the knock board's heartbeat, as read from this firmware. Values: 49 bytes, one per internal fault index (r7): the Honda code number stored for that fault (03 MAP, 06 ECT, 07 TPS, 0Eh = 14 idle valve, 14h = 20 ELD ...), 00 = no code. Values shown as stored.

## In the code

LCB A,tbl\_6c99[ACC] with A = fault index r7 at 4A62 gives r6, the number passed to the fault store CAL 5341; 23B2 and 4A8A re-read it to verify r6 (BRK 43h on mismatch). Firmware plumbing, companion of 6C68h.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with torque reduction and the knock failsafe, with the knock sensor on and no knock board, with the knock sensor on, no knock board and VTEC off, with the knock sensor on, no knock board and the low-cam failsafe table raised, with a coolant sensor fault.

The same table in the other firmware type: [[P28 Fault Code Numbers by Fault Index|P28-Fault-Code-Numbers-by-Fault-Index]].

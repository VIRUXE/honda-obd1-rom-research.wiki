**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6F55` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | 49 bytes |
| Units | as stored |
| How sure | High, carried from the P30 type |

Values: 49 bytes, one per internal fault index (r7): the Honda code number stored for that fault (03 MAP, 06 ECT, 07 TPS, 0Eh = 14 idle valve, 14h = 20 ELD ...), 00 = no code. Carried from the table at 0x6C99 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 92%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

LCB A,tbl\_6c99[ACC] with A = fault index r7 at 4A62 gives r6, the number passed to the fault store CAL 5341; 23B2 and 4A8A re-read it to verify r6 (BRK 43h on mismatch). Firmware plumbing, companion of 6C68h.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Fault Code Numbers by Fault Index|P30-Fault-Code-Numbers-by-Fault-Index]].

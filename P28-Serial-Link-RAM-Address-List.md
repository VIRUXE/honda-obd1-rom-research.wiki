**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6E18` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 128 x 1 words |
| Units | as stored |
| How sure | High, carried from the P30 type |

128 words, each the RAM address of one byte the diagnostic serial link can send (0400h: not available); entry n is at 0x6E18 + 2n (read at 0x0234 as tbl\_6e12 plus an offset). Values: Three parts. 6B56..6B5B: last 6 bytes (08 0A 0B 0C 0D 00) of the 20-byte low-cam knock failsafe table that starts at 6B48. 6B5C..6C5B: 128 little-endian words, each the RAM address of one byte the diagnostic serial link can send (0400h = not available); entry n is at 6B5C + 2n. 6C5C..6C67: 12 of the 13 timer reload bytes copied to RAM 1A9h..1B5h at start-up and on fault clear (read as tbl\_6ab3[DP] at 2511 and 262B, the 13th is 6C68).. Carried from the table at 0x6B56 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

int\_serial\_rx 0211..0225: index = tx byte counter r5 (37Dh, 3 for the first data byte, 266E..2673) + request offset r3 (37Bh), doubled and added to 6B56, LC A,[DP] gives the address and LB A,[DP] the byte sent to STBUF (0228). First real entry is therefore 6B5C. Entries 20h.. are 320h..34Fh, the stored faults and freeze frame.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with a serial tester reading RAM through the list.

The same table in the other firmware type: [[P30 Serial Link RAM Address List|P30-Serial-Link-RAM-Address-List]].

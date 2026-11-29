**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6F55` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 49 x 1 bytes |
| Units | as stored |
| How sure | High |

Rows are the internal fault indexes, each named by the code number this ROM stores for it at 0x6F55 (the factory values; changing that table renames nothing here). Code names are the usual Honda OBD1 ones; code 24 is the knock board's heartbeat, as read from this firmware. Values: 49 bytes, one per internal fault index (r7): the Honda code number stored for that fault (03 MAP, 06 ECT, 07 TPS, 0Eh = 14 idle valve, 14h = 20 ELD ...), 00 = no code. Named from the P30 type's table at 0x6C99; traced again in this ROM's code and read in the emulator (build/emu/cover-p28). Values shown as stored.

## In the code

7A07..7A15: LB A,r7 ; LCB A,tbl\_6f55[ACC] gives the code number; 00 skips the store, else 53E1 stores it; 5403..540A re-read it and compare with r6 (also 26BD). Read in the coolant-fault drive. With every byte raised by 2 the faults with no code (00) got one and the injector time, idle valve and purge output changed in that drive: the number chosen decides more than the code shown.

## In the emulator

With every byte raised by 2: injector time +12 % at key off pause (coolant fault drive) and -11 % at idle 2 (coolant fault drive) (and in 4 more legs); spark +3.8° at key off pause (coolant fault drive) and +3.8° at cranking 2 (coolant fault drive) (and in 3 more legs); idle valve duty -0.8 points at key off pause (coolant fault drive) and -0.8 points at idle 2 (coolant fault drive) (and in 4 more legs); 1 more kinds of output changed. The code read this table only with knock control on, no knock board and the failsafe tables filled, with knock control on, no knock board, the failsafe tables filled and VTEC off, with a coolant sensor fault, with the idle valve unplugged, with the P4.6 check bypassed and a knock retard above 7Fh, with the second retard curve, the P4.6 check bypassed and a knock retard above 7Fh.

The same table in the other firmware type: [[P30 Fault Code Numbers by Fault Index|P30-Fault-Code-Numbers-by-Fault-Index]].

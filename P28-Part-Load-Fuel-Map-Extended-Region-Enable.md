**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60EE` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Low, carried from the P30 type |

Values: option byte, FF = on (stock), 00 = off; sets flag 216h.1 (copied to 116h.1). Carried from the table at 0x6008 of the P30 type, whose code this was read from (the tables were paired by code 12); the RAM addresses named are that ROM's.

## In the code

5599: SLLB A, MB 216h.1,C. Tests at 15D4, 1627, 16B5, all in the routine that reads the 20 x 10 maps tbl\_744c/tbl\_7514: when set, the MAP threshold from tbl\_6122 is lowered by 40h (or tbl\_6136 is used) and a delayed flag 11Eh.3 (timers 185h-187h) lets the map value be used in that extra region; when clear the factor is the neutral 40h there. The purpose of those maps is not established, so the name is by mechanism only.

## In the emulator

With the switch the other way: spark +0.6° at stall test (automatic drive).

The same table in the other firmware type: [[P30 Part-Load Fuel Map Extended Region Enable|P30-Part-Load-Fuel-Map-Extended-Region-Enable]].

**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60ED` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium, carried from the P30 type |

Values: option byte, FF = on (stock), 00 = off; sets flag 227h.7. Carried from the table at 0x6007 of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's.

## In the code

5591: SLLB A, MB 227h.7,C. Only test at 0BF7: when clear the ignition term 238h is forced to 0; when set, with rpm code 236h above 70h/78h, intake temperature byte below B5h, road speed flag 21Ah.3 set and no 213h.1/21Dh.5/21Ah.4, 238h ramps to the MAP lookup of tbl\_6a34 scaled by 254h (tbl\_6a28 by coolant). 238h is summed at 0ED5 into the group that is negated at 5CF3, so it is a retard.

## In the emulator

With the switch the other way: injector time +249 % at cold lift off (cold drive); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).

The same table in the other firmware type: [[P30 Load Ignition Retard Enable (Moving, Above 1750 rpm)|P30-Load-Ignition-Retard-Enable-(Moving,-Above-1750-rpm)]].

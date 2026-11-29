**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6007` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, FF = on (stock), 00 = off; sets flag 227h.7.

## In the code

5591: SLLB A, MB 227h.7,C. Only test at 0BF7: when clear the ignition term 238h is forced to 0; when set, with rpm code 236h above 70h/78h, intake temperature byte below B5h, road speed flag 21Ah.3 set and no 213h.1/21Dh.5/21Ah.4, 238h ramps to the MAP lookup of tbl\_6a34 scaled by 254h (tbl\_6a28 by coolant). 238h is summed at 0ED5 into the group that is negated at 5CF3, so it is a retard.

## In the emulator

With the switch the other way: idle valve duty +4.5 points at cold lift off (cold drive).

The same table in the other firmware type: [[P28 Load Ignition Retard Enable (Moving, Above 1750 rpm)|P28-Load-Ignition-Retard-Enable-(Moving,-Above-1750-rpm)]].

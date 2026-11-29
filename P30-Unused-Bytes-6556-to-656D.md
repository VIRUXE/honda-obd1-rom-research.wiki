**obd1-p30.xdf**, category [[P30 Unused Bytes|P30-Unused-Bytes]]. Address `0x6556` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | 24 bytes |
| Units | as stored |
| How sure | Filler |

Filler, all 00h: the layout found for the table at 0x6548 does not read these bytes.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with torque reduction requested at level 2.

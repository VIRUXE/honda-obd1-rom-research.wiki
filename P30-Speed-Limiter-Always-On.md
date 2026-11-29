**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x7A4D` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked: the road speed limiter runs even while flag 116h.2 is clear (0x7A3E to 0x7A47). On in the factory ROM, but the speed it cuts at is FFh, so it never acts. Among the instructions (0x7A4D) in the ROM with number 230; the P28 type has the same switch at 0x60EF.

The same table in the other firmware type: [[P28 Speed Limiter Always On|P28-Speed-Limiter-Always-On]].

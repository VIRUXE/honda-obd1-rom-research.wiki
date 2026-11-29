**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x5EEE` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

With the automatic gearbox (flag 216h.3), bit 7 of this byte goes into the specification byte 398h that the diagnostic serial link reports (0x5ED1 to 0x5EE0); it changes nothing else. Among the instructions (0x5EEE) in the ROM with number 230.

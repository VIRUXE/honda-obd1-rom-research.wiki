**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6CCA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 3 bytes |
| Units | as stored |
| How sure | Low |

Values: 3 fixed bytes (20 92 05) copied to the status block 394h..396h. Values shown as stored.

## In the code

48CD-48DD: loop LCB A,[X1] / MOVB [DP],A from 6CCA to 6CCC into 394h-396h, the start of the block 394h-3A9h that the same routine fills with a specification code (397h), option flags (398h) and live values. What the three bytes mean (date or part code) is not shown by the code.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Data Link Identification Bytes|P28-Data-Link-Identification-Bytes]].

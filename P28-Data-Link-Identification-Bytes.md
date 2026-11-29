**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6F86` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 3 bytes |
| Units | as stored |
| How sure | Low |

Values: 3 fixed bytes (40 94 05) copied to the status block 3A4h..3A6h; 6 is added to the first byte when the option byte at 7BA5h is non-zero and bit 6 of [3CFh] is set. Values shown as stored.

## In the code

Same item as the P30 type's 6CCAh (hint confirmed). 7B36..7B42 and 5206..5213: MOV X1,#6F86h ; LCB A,[X1] ; (ADDB A,#6 on carry) ; DP = 3A4h ; STB A,[DP], then a loop LCB A,[X1] / MOVB [DP],A until X1 = 6F89h. What the bytes mean is not shown by the code.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Data Link Identification Bytes|P30-Data-Link-Identification-Bytes]].

**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6DA0` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 5 bytes |
| Units | as stored (firings) |
| How sure | High |

The count for gear index 0 is the byte at 0x6D9F, the last value of Tip-In Ignition Retard vs Engine Speed (0x0E72 to 0x0E7A reads 0x6D9F plus the gear index 251h). Values: 6 bytes indexed by the gear byte 251h (0..5): number of passes the tip-in retard is held before it decays. Stock 15h 01h 06h 04h 01h 01h; byte 0 is also the last value of the curve at 6D92h. Values shown as stored.

## In the code

0E72..0E7A: LB A,251h ; EXTND ; LCB A,6D9Fh[ACC] ; MOVB 250h,A when a retard is started; 0E97..0EA0: while 250h is not zero it is counted down and the retard 239h falls by 1 per pass, afterwards by 8 (0EC9). 251h is the gear index that also reads 6DCFh at 47B4..47B6. The P30 type keeps this table in its code area (5B2Eh).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

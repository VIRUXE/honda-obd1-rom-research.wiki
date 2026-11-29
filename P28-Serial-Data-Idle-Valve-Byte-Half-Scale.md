**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60F6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | 2 bytes |
| Units | as stored |
| How sure | Medium |

Values: 2 bytes: byte 0 = option, 00 (stock) = the idle valve command 260h and the stored idle value [30Ch] are reported as word x 4 / 256 (FFh on overflow), non-zero = word x 2 / 256; byte 1 (60F7h) is not read by any instruction. Values shown as stored.

## In the code

5298-52C2 and on: LCB A,tbl\_60f6 ; MOVB r0,A ; L A,260h ; SLL A ; a second SLL only when r0 = 0 ; high byte to 3A9h, then the same for [30Ch] to the next data byte. In the P30 type this choice is made by 600C (57DA-57F4, bytes 399h/39Ah); here 600C's other role is at 60F3h and the scale has its own byte.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

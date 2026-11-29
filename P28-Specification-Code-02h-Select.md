**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60F5` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock); with 60F2h non-zero: non-zero gives specification code 02h, zero lets the code be 08h, 10h or 04h by 216h.0 and 217h.6.

## In the code

Position of the P30 type's 600E in the specification code routine (P30 4908): 5236-5251 MOVB r0,#02h ; 60F2h = 0 -&gt; done ; LCB A,tbl\_60f5 ; JNE 5253 keeps 02h, else 08h / 10h / 04h. The hint (600E) is right for this read only: the strap-enable role of 600E (P30 568B) does not exist here and the 216h.0 tests around it are NOPs. Not read anywhere else.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

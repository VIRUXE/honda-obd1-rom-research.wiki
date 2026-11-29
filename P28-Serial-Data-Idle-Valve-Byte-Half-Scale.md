**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60F6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked (any value but 00): the idle valve command 260h and the stored idle value [30Ch] are reported on the serial link as word x 2 / 256; clear (00, the factory value): as word x 4 / 256, FFh on overflow (0x5298 to 0x52C2). The byte after it, 0x60F7, is read by no instruction.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

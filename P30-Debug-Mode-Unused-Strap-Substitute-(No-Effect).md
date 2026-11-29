**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6017` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when 6011 is non-zero; copied to the scratch flag PSWL.4 and never used.

## In the code

563C -&gt; 5646 MB PSWL.4,C. PSWL.4 is read only at 566D, on the 6011 = 0 path (where it holds bit 6 of strap input 3BFh and becomes 227h.2); with 6011 non-zero 227h.2 comes from 6019 instead, and neither caller (24C4, 3947) reads PSWL.4 after the return.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

The same table in the other firmware type: [[P28 Debug Mode: Unused Strap Substitute (No Effect)|P28-Debug-Mode-Unused-Strap-Substitute-(No-Effect)]].

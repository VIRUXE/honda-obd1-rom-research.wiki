**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6101` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium, carried from the P30 type |

Values: option byte used only when 6011 is non-zero; copied to the scratch flag PSWL.4 and never used. Carried from the table at 0x6017 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

## In the code

563C -&gt; 5646 MB PSWL.4,C. PSWL.4 is read only at 566D, on the 6011 = 0 path (where it holds bit 6 of strap input 3BFh and becomes 227h.2); with 6011 non-zero 227h.2 comes from 6019 instead, and neither caller (24C4, 3947) reads PSWL.4 after the return.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Debug Mode: Unused Strap Substitute (No Effect)|P30-Debug-Mode-Unused-Strap-Substitute-(No-Effect)]].

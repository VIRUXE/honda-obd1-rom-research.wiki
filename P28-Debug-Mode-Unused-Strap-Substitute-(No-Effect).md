**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6101` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when test mode 60FBh is non-zero; copied to the scratch flag PSWL.4, which test mode never reads afterwards. Named from the P30 type's table at 0x6017; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

6054..6063: r0 (60FBh) non-zero -&gt; LCB A,tbl\_6101 ; SLLB A ; MB PSWL.4,C. With r0 = 0 PSWL.4 holds bit 6 of strap 3C7h and 608A copies it to 227h.2 (no lock-up control); with r0 non-zero 227h.2 comes from 6103h (6083) and PSWL.4 is not read again. In the test-mode survey flipping it moved one RAM byte by 1 and no output.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and test-mode set-up drives. The code read this table only in test mode.

The same table in the other firmware type: [[P30 Debug Mode: Unused Strap Substitute (No Effect)|P30-Debug-Mode-Unused-Strap-Substitute-(No-Effect)]].

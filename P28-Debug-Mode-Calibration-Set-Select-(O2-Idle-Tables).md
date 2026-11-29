**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60FE` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when test mode 60FBh is non-zero; FF (stock) sets flag 216h.0, 00 clears it; with 60FBh = 0 the flag is set when 7BA5h is non-zero (00 here), else it is the inverted bit 6 of strap input 3CFh. Named from the P30 type's table at 0x6014; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

5FEA..5FF3: r0 (60FBh) non-zero -&gt; LCB A,tbl\_60fe ; SLLB A ; 5FFC -&gt; 7B80 MB 216h.0,C. With r0 = 0, 7B70..7B7D: SC ; LCB A,tbl\_7ba5 ; JNE keeps C = 1, else bit 6 of r2 (strap 3CFh) inverted at 5FF9. What 216h.0 selects was read in the P30 type (O2 switch threshold, closed-loop table offset, idle tables, shift-up table offset). In the test-mode set-up (build/emu/cover-p28/tm.bin) flipping it moved many RAM bytes and the injector time only slightly.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and test-mode set-up drives. The code read this table only in test mode.

The same table in the other firmware type: [[P30 Debug Mode: Calibration Set Select (O2/Idle Tables)|P30-Debug-Mode-Calibration-Set-Select-(O2-Idle-Tables)]].

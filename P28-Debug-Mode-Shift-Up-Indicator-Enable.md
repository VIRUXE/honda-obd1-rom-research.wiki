**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6102` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when test mode 60FBh is non-zero; 00 (stock) clears flag 227h.3 (shift-up indicator); with 60FBh = 0 the flag is set only when 60F3h is non-zero (00 here). Named from the P30 type's table at 0x6018; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

6065..606E: r0 (60FBh) non-zero -&gt; LCB A,tbl\_6102 ; SLLB A ; 607B MB 227h.3,C. With r0 = 0, 6071..6078: RC ; LCB A,tbl\_60f3 ; JEQ keeps C = 0, else SC. 227h.3 is tested at 4EDC before the shift-up indicator code (4F03, tables 6C3Ch and 6C52h). In the test-mode survey (automatic) flipping it changed the board output read as the interlock.

## In the emulator

With the switch the other way: spark +0.6° at stall test (test-mode set-up drive); output interlock high 1 to 100 % of the time at stop in gear (test-mode set-up drive) and 0 to 100 % of the time at idle in gear (test-mode set-up drive). The code read this table only in test mode.

The same table in the other firmware type: [[P30 Debug Mode: Shift-Up Indicator Enable|P30-Debug-Mode-Shift-Up-Indicator-Enable]].

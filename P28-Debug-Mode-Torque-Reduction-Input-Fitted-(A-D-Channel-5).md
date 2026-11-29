**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6100` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Low |

Values: option byte used only when test mode 60FBh is non-zero; 00 (stock) clears flag 216h.5; with 60FBh = 0 the flag is 0 while 60F2h is non-zero (FF here), else bit 7 of strap input 3C7h. Named from the P30 type's table at 0x6016; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

603C..6045: r0 (60FBh) non-zero -&gt; LCB A,tbl\_6100 ; SLLB A ; 6051 MB 216h.5,C. With r0 = 0, 6048..6050: RC ; LCB A,tbl\_60f2 ; JNE leaves C = 0 ; else LB A,r1 (3C7h) ; SLLB. 216h.5 (11Eh.5) gates the torque reduction input: 10F4 samples ADCR5H into 0D7h only when it is set (in the test-mode survey 0D7h went from 0 to 80h), and the request code 10FB..1218 follows.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and test-mode set-up drives. The code read this table only in test mode.

The same table in the other firmware type: [[P30 Debug Mode: Torque Reduction Input Fitted (A/D Channel 5)|P30-Debug-Mode-Torque-Reduction-Input-Fitted-(A-D-Channel-5)]].

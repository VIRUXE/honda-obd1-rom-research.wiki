**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6105` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when test mode 60FBh is non-zero; FF sets flag 356h.1, 00 (stock) clears it; with 60FBh = 0 the flag is set when strap input 3CBh is 80h or more. Named from the P30 type's table at 0x601B; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

60BD..60C6: r0 (60FBh) non-zero -&gt; LCB A,tbl\_6105 ; SLLB A ; 60D2..60D5 MB [356h].1,C (strap path 60C9..60CF). 356h.1 is tested in the serial receive interrupt at 021F (clear: JBR to 029D) and at 2876, where it picks the serial set-up (STCON 1Ch, SRCON 8Ch, reload DFh when clear; 31h, A1h, FBh when set). No serial request was sent in the emulator: flipping it moved RAM bytes but no output.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and test-mode set-up drives. The code read this table only in test mode.

The same table in the other firmware type: [[P30 Debug Mode: Serial Data Link Enable|P30-Debug-Mode-Serial-Data-Link-Enable]].

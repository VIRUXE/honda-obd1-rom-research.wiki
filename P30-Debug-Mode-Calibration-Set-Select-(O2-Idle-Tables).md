**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6014` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when 6011 is non-zero; FF (stock) sets flag 216h.0, 00 clears it; with 6011 = 0 the flag is the inverted bit 6 of strap input 3C7h.

## In the code

55F4 -&gt; 5601 MB 216h.0,C. 216h.0 (116h.0) is tested at 19A9 (O2 switch threshold 1Fh or baro-dependent 21h/1Fh), 1B9A (offset into the closed-loop table at 60EA), 1BE2 (640h or 6E0h period limit), 4125 (idle table tbl\_63a3/63d3 or +18h), 46DB-4739 (shift-up table offset), 48F8-4913 (specification code), 565B (copied to 227h.3 when 600C is set), 5691.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

The same table in the other firmware type: [[P28 Debug Mode: Calibration Set Select (O2/Idle Tables)|P28-Debug-Mode-Calibration-Set-Select-(O2-Idle-Tables)]].

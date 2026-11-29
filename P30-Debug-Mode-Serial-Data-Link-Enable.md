**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x601B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when 6011 is non-zero; FF (stock) sets flag 354h.1; with 6011 = 0 the flag is set when strap input 3C3h is 80h or more.

## In the code

56A2 -&gt; 56B5 MB [354h].1,C (strap path 56A9-56AF). 354h.1 is tested once, at 0209 in the serial receive interrupt: clear jumps to 0287, which only clears the receiver status bits and discards the byte. CPU\_CORE.md ties 3C3h to R50/J11.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

The same table in the other firmware type: [[P28 Debug Mode: Serial Data Link Enable|P28-Debug-Mode-Serial-Data-Link-Enable]].

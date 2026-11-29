**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6105` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium, carried from the P30 type |

Values: option byte used only when 6011 is non-zero; FF (stock) sets flag 354h.1; with 6011 = 0 the flag is set when strap input 3C3h is 80h or more. Carried from the table at 0x601B of the P30 type, whose code this was read from (the tables were paired by code 10, order); the RAM addresses named are that ROM's.

## In the code

56A2 -&gt; 56B5 MB [354h].1,C (strap path 56A9-56AF). 354h.1 is tested once, at 0209 in the serial receive interrupt: clear jumps to 0287, which only clears the receiver status bits and discards the byte. CPU\_CORE.md ties 3C3h to R50/J11.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Debug Mode: Serial Data Link Enable|P30-Debug-Mode-Serial-Data-Link-Enable]].

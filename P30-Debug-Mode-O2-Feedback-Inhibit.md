**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x601A` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 219h.4; with 6011 = 0 the flag comes from the ELD-pin strap under 600D/600E.

## In the code

5677 -&gt; 569A MB 219h.4,C. 219h.4 is tested at 19C8 (119h.4: O2 sensor check skipped, exit 1A34 shared with O2 option 119h.1 clear) and 4183 (closed-loop ready flag 219h.0 cleared, 223h.3 set, as at 4174 for no O2 sensor).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

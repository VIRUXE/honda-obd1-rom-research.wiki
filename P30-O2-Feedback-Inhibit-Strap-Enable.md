**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x600D` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock), non-zero = on.

## In the code

5957 (from 567E, only when 6011 = 0 and ELD flag 217h.6 is clear): non-zero makes 219h.4 = (ELD input 3C6h &lt; 9Ah) at 5694-569A. 219h.4 is tested at 19C8 (skips the O2 sensor check, same exit as O2 option 119h.1 clear) and 4183 (clears the closed-loop ready flag 219h.0). Also 48E6: non-zero sets specification code 397h = 20h.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

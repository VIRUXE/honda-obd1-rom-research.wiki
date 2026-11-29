**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x600E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock), non-zero = on.

## In the code

568B: used when 600D = 0 and 600B is non-zero: non-zero and 216h.0 set makes 219h.4 = (3C6h &lt; 9Ah), the same strap read as 600D (5694). 48F2/4908: with 600B it also selects the specification code in 397h (20h when 216h.0 is set, 02h when clear, instead of 01h/08h/10h/04h).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

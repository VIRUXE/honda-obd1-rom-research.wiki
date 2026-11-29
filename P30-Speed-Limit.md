**obd1-p30.xdf**, category [[P30 Limits|P30-Limits]]. Address `0x1831` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | one byte |
| Units | km/h (shown = stored) |
| How sure | Hand-named, read from the code |

Road speed of the speed limiter, in km/h. 255 means none. This number is inside an instruction (CMPB 0B4h at 0x182E) of the ROM with number 230; do not use it on another ROM without checking.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

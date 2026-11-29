**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x7E11` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Hand-named, read from the code |

Idle valve opening added to both base openings (264h and 266h) by coolant temperature while flag 22Bh.2 is set (0x7E06 to 0x7E0C, kept in 2FCh, added at 0x7E34 and 0x7E42). All zero in the factory ROM. Among the instructions (0x7E11) in the ROM with number 304.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

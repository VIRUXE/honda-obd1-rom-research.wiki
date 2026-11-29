**obd1-p30.xdf**, category [[P30 VTEC|P30-VTEC]]. Address `0x11CA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | one byte |
| Units | °C (temperature byte) |
| How sure | Hand-named, read from the code |

VTEC comes on only when the coolant is warmer than this. This number is inside an instruction (CMPB 0C1h at 0x11C7) of the ROM with number 230; do not use it on another ROM without checking.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

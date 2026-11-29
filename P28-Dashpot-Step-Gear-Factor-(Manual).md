**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x794D` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 6 bytes |
| Units | (shown = stored / 128) |
| How sure | Hand-named, read from the code |

Multiplier on the dashpot step by gear index 251h with the manual gearbox (0x7927 to 0x7943; the automatic uses 1.00): 1.00 changes nothing. Among the instructions (0x794D) in the ROM with number 304; the first byte, for gear index 0, is FFh in the factory ROM.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x7CB9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) |
| Units | ° (shown = stored / 4) |
| How sure | Hand-named, read from the code |

Ignition advance by throttle position added to the ignition sum (0x7C83 to 0x7C8A, kept in 2FFh, added at 0x7C94) while A/T Throttle Ignition Advance Enable is on and its conditions hold. All zero in the factory ROM. Among the instructions (0x7CB9) in the ROM with number 304.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

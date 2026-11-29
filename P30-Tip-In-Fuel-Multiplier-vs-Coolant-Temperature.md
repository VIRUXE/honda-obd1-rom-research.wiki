**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6297` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 128) |
| How sure | Medium |

Values: fuel factor, byte / 128 (8Ah = 1.08 cold, 20h = 0.25 hot). Breakpoints: coolant temperature.

## In the code

5765 (from 4014): LB A,0C1h, VCAL 0 at 4017, stored to 175h; 1EC6: 176h = 1E2h x 175h / 128 (MUL, SLL, ROL), where 1E2h is the throttle-opening enrichment from tbl\_61eb (1338); 176h is a lower bound on the injection amount at 1F88. The placeholder gives no input; it is coolant temperature.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

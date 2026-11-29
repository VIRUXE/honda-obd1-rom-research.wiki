**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6146` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 128) |
| How sure | Medium |

Values: factor byte / 128 (80h = 1.0 cold, 8Bh = 1.086 hot), multiplied into the Open Loop Enrichment Map value (16Dh, used at 0x170B). Breakpoints: coolant temperature (0C1h).

## In the code

3FAA..3FB7 VCAL 0, stored in 16Dh; 170B..170E multiplies the halved cell of tbl\_744c/tbl\_7514 (looked up at 169D) by 16Dh / 128 through 50A5 on the way to fuel factor 152h. 3FAF also compares 0C1h with the byte at 6148 (1Fh) to set the hot flag 219h.5 tested at 16FC. What the 744C map is rests on the wiki ('target lambda').

## In the emulator

With its values raised by a quarter: injector time +14 % at full throttle (second warm drive) and +14 % at lift off (and in 6 more legs).

The same table in the other firmware type: [[P28 Open Loop Enrichment Coolant Multiplier|P28-Open-Loop-Enrichment-Coolant-Multiplier]].

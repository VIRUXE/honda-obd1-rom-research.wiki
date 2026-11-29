**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6253` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | (shown = stored / 128) |
| How sure | Medium |

Values: factor byte / 128 (80h = 1.0 cold, 8Bh = 1.086 hot), multiplied into the Open Loop Enrichment Map value (17Fh, used at 0x1832). Breakpoints: coolant temperature (0D9h), 6 points.

## In the code

Same table as the P30 type's 6146 (same bytes; the align file's pairing of 6146 with 625Fh is wrong). 462D-463C: LB A,0D9h ; MOV X1,#tbl\_6253 ; CMPCB A,2[X1] ; MB 219h.5,C (hot flag from the breakpoint 1Fh at 6255h) ; CAL 5839 (pair interpolation) ; STB A,17Fh. 1832-183F multiplies the map-derived factor by 17Fh / 128 (MULB, SLLB, ROLB) on the way to the open-loop fuel factor. A 6-pair curve, not plain data.

## In the emulator

With its values raised by a quarter: injector time +14 % at lift off and +14 % at coast 2 (second warm drive) (and in 6 more legs).

The same table in the other firmware type: [[P30 Open Loop Enrichment Coolant Multiplier|P30-Open-Loop-Enrichment-Coolant-Multiplier]].

**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6176` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: fuel factor, byte / 128 (stock all 80h = 1.0), multiplied into the open-loop enrichment only while the knock retard 243h is 0Ch (3 degrees) or more (0x1712 to 0x173A). Breakpoints: engine speed (linear rpm code 0AAh, 35.21 rpm per step).

## In the code

1732-1734 select it and the linear rpm code 0AAh when the high-cam flag 11Fh.1 is set; same use as the low-cam table (VCAL 0 at 1737, 173A, result in 152h). The placeholder's engine speed is right but the breakpoints are linear codes, not low-cam codes.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

The same table in the other firmware type: [[P28 Open Loop Enrichment Knock Multiplier vs RPM (High Cam)|P28-Open-Loop-Enrichment-Knock-Multiplier-vs-RPM-(High-Cam)]].

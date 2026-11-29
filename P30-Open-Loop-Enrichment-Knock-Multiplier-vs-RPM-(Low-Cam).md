**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x616A` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Values: fuel factor, byte / 128 (stock all 80h = 1.0), multiplied into the open-loop enrichment only while the knock retard 243h is 0Ch (3 degrees) or more (0x1712 to 0x173A). Breakpoints: engine speed (low-cam rpm code 12Dh).

## In the code

172C selects it when the high-cam flag 11Fh.1 is clear; VCAL 0 at 1737, multiplied at 173A (CAL 50A5, /128) with the enrichment from the 744C/7514 map and the coolant factor 16Dh, clamped at 173D-174E and stored as open-loop fuel factor 152h (40h = 1.0) at 1758.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

The same table in the other firmware type: [[P28 Open Loop Enrichment Knock Multiplier vs RPM (Low Cam)|P28-Open-Loop-Enrichment-Knock-Multiplier-vs-RPM-(Low-Cam)]].

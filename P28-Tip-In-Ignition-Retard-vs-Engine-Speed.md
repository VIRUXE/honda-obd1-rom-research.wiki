**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6D92` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Medium |

Its last byte, 0x6D9F, is also the hold count for gear index 0 of Tip-In Ignition Retard Hold Count by Gear. Values: 7 pairs (rpm code, retard byte): ignition retard before gear scaling, byte / 4 degrees (15h to 40h); result = value x gear factor 252h / 128. The 14th byte of the curve is 6D9Fh, shared with the first entry of the hold-count table. Breakpoints: engine speed (low-cam rpm code 238h).

## In the code

Same table as the P30 type's 6AE7h (hint confirmed). 0E7D..0E92: MOV X1,#6D92h ; LB A,238h ; CAL 5839 ; MOVB r0,252h (gear factor from 6DCFh, 47B6) ; MULB ; SLL ; high byte to 239h (0ED3). Manual only (0E2D), coolant warm, 5..120 km/h, rpm code 40h..C0h. Placeholder length 13 is one short: the pair lookup reads 14 bytes.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Tip-In Ignition Retard vs Engine Speed|P30-Tip-In-Ignition-Retard-vs-Engine-Speed]].

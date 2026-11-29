**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6016` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Low |

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 216h.5; with 6011 = 0 the flag is bit 7 of strap input 3BFh if 600B = 0, else 0.

## In the code

5624 -&gt; 5634 MB 216h.5,C. 216h.5 (116h.5) gates: 104F sampling ADCR5H into 0BFh and the stepped cylinder-cut logic 107C-1156 (levels from tbl\_584d, patterns tbl\_65c6, feedback P4.6); 271E toggling output P0.6; 3D68/3D88 the two faults 9Bh.1 and 9Bh.0 (fault indexes 26 and 25). That this is a traction-control style torque request is inferred from the cut patterns, not shown; thresholds are FFh/00h in this ROM.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

The same table in the other firmware type: [[P28 Debug Mode: Torque Reduction Input Fitted (A/D Channel 5)|P28-Debug-Mode-Torque-Reduction-Input-Fitted-(A-D-Channel-5)]].

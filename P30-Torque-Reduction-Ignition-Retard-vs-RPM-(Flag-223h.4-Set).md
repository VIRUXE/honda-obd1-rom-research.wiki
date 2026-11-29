**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x659A` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Medium |

Values: ignition retard, byte / 4 deg, stored in 23Bh; stock all FFh (unused). The second curve (659Ah) is taken when 223h.4 is set. Breakpoints: engine speed, low-cam rpm code 236h; two 22-point curves of 44 bytes each.

## In the code

597A..0C92..5825: when the request level 1CAh is 1, MOV X1,#tbl\_656e (tbl\_5869 instead when 0A0h.1 is set, +2Ch when 223h.4 = knock retard 243h above 7Fh) ; LB A,236h ; VCAL 0 ; STB A,23Bh (0C9D), one of the retard terms summed at 0EE1 and negated at 5CF3. Level 3 forces FFh (0C95). Level comes from ADCR5H (0BFh) / P4.6 at 107C..1164; who sends it is not shown by the code. Placeholder shape is wrong: these are curves.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and torque reduction and knock failsafe set-up drives. The code read this table only with the torque reduction input switched on, with torque reduction and the knock failsafe.

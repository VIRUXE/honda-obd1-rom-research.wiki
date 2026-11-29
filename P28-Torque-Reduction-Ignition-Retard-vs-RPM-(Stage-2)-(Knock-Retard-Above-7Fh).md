**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x678A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Medium |

Values: ignition retard, byte / 4 deg, stored in 23Dh; stock all FFh (unused). The second curve (678Ah) is taken when 221h.6 is set. Breakpoints: engine speed, low-cam rpm code 238h; two 22-point curves of 44 bytes each. Note: used in place of the second curve while the knock retard 246h is above 7Fh (0x0D5B adds 2Ch). the P28 board holds port pin P4.6 high (pull-up R93), so the check at 0x4E29 keeps a stock board out of torque reduction; in the emulator, with that check bypassed in the code and the knock failsafe tables at 90h, the code read it, but filling it with 40h moved no spark in that drive.

## In the code

0D50..0D55: MB C,0B8h.6 ; MOV X1,#675Eh replaces 6706h when 0B8h.6 is set, i.e. the request 0D7h is above the first threshold row of 66EAh (1175) while the level is still 1; same use as 6706h. The hint is wrong: the P30 type's 656Eh is the partner 6706h; this one corresponds to the P30 type's code-area table 5869h (taken there when 0A0h.1 is set).

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and second retard curve and high knock retard set-up drives. The code read this table only with the P4.6 check bypassed and a knock retard above 7Fh, with the second retard curve, the P4.6 check bypassed and a knock retard above 7Fh.

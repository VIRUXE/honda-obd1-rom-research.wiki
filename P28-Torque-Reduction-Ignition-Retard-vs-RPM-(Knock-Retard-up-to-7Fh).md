**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6706` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Medium |

Used while flag 221h.6 is clear, that is while the knock retard 246h is 7Fh or less (0x0D3A to 0x0D5B). Values: ignition retard, byte / 4 deg, stored in 23Dh; stock all FFh (unused). The second curve (6732h) is taken when 221h.6 is set (knock retard 246h above 7Fh). Breakpoints: engine speed, low-cam rpm code 238h; two 22-point curves of 44 bytes each. Note: the P28 board holds port pin P4.6 high (pull-up R93), so the check at 0x4E29 keeps a stock board out of torque reduction; in the emulator, with that check bypassed in the code, filling this curve with 40h retarded the spark by up to 24.5 degrees at cruise and 9.8 at full throttle.

## In the code

Same table as the P30 type's 656Eh (the default of the pair there too). 0D47..0D64: when the request level 19Ch is 1, MOV X1,#6706h (675Eh instead when 0B8h.6 is set) ; ADD X1,#2Ch if 221h.6 ; LB A,238h ; CAL 5839 ; STB A,23Dh (0D76), one of the retard terms summed at 0FAF. Level 3 forces FFh while the coolant byte is below FFh (0D66..0D74). Placeholder shape is wrong: these are curves.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and torque reduction set-up with the P4.6 check bypassed drives. The code read this table only with torque reduction requested and the P4.6 check bypassed in the code, with the second retard curve chosen and the P4.6 check bypassed, with the P4.6 check bypassed and a knock retard above 7Fh, with the second retard curve, the P4.6 check bypassed and a knock retard above 7Fh.

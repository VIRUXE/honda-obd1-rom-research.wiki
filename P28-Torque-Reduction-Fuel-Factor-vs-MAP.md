**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x66DC` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: MAP code, kPa) |
| Units | (shown = stored / 256) |
| How sure | Medium |

Values: fuel factor, byte / 256 (FFh = no reduction); 7 pairs; stock all FFh. Breakpoints: MAP code 132h.

## In the code

Same table as the P30 type's 6548h. 1A4C JBS 125h.4 -&gt; 1AA8: LB A,132h ; MOV X1,#66DCh ; CAL 5839 ; stored in 166h (1ADD), which multiplies the fuel term at 1F4F..1F58. 125h.4 is the torque-reduction state set at 11FB; the feature is off in stock (inline thresholds FFh at 10FB..115F).

## In the emulator

With its values raised by a quarter: injector time -25 % at load (torque reduction level-2 set-up with the P4.6 check bypassed drive) and -24 % at tip in (torque reduction level-2 set-up with the P4.6 check bypassed drive) (and in 4 more legs). The code read this table only with torque reduction requested at level 2 and the P4.6 check bypassed.

The same table in the other firmware type: [[P30 Torque Reduction Fuel Factor vs MAP|P30-Torque-Reduction-Fuel-Factor-vs-MAP]].

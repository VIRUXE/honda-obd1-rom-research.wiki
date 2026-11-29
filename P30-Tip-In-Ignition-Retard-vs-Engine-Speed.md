**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6AE7` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Medium |

Values: ignition retard before gear scaling, byte / 4 degrees (15h to 40h); result = value x gear factor 250h / 128. Breakpoints: engine speed (low-cam rpm code).

## In the code

5AE4 -&gt; 0DF3: LB A,236h, VCAL 0, MULB with r0 = 250h (gear correction), SLL, high byte to 237h (0E30); hold count 24Eh from tbl\_5b2e[gear]. 237h is scaled by a throttle curve (tbl\_5b34, 5B18) into er3 before the terms that are negated at 5CF3, so it retards. The placeholder gives no input; it is engine speed.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Tip-In Ignition Retard vs Engine Speed|P28-Tip-In-Ignition-Retard-vs-Engine-Speed]].

**obd1-p30.xdf**, category [[P30 Outputs|P30-Outputs]]. Address `0x641C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: MAP code, kPa) |
| Units | as stored (firings) |
| How sure | Medium |

Values: delay in passes of the engine calculation (counted down once per pass at 0A8A), loaded into 386h; stock FFh at both points (VCAL 2 layout: x high, y, x low, y). Breakpoints: MAP code 235h, two points (FFh and 00h). Values shown as stored.

## In the code

0A72..0A83: on a change of 226h.5 (EGR lift 2F2h above the inline threshold at 0A48, FFh in this calibration) with 226h.5 now set, LB A,235h ; VCAL 2 loads timer 386h; while it runs 219h.6 keeps its old state (0A84..0A8F). 219h.6 selects the 11-row alternative fuel and ignition maps 71D6h/73DEh (1259, 0B61). Only runs with 216h.7 (option 6009h, 00 here) and 216h.3 set. EGR is inferred from ADCR3H -&gt; 2F5h/2F2h (29A1..29E6), code 12 and the wiki's name for 6009h. Placeholder input is right.

## In the emulator

With its values raised by a quarter: spark +30.9° at cruise 3 (EGR set-up drive) and +4.4° at cruise 2 (EGR set-up drive) (and in 1 more leg); fuel cut - became stop 2500 rpm at cruise 3 (EGR set-up drive); number of injections 252 to 196 at cruise 3 (EGR set-up drive). The code read this table only with EGR switched on and its thresholds in the code opened.

The same table in the other firmware type: [[P28 EGR Map Switch-On Delay vs MAP|P28-EGR-Map-Switch-On-Delay-vs-MAP]].

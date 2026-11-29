**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6AD9` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium |

Values: throttle position, raw 8-bit sample 0BBh (5Ah to 40h); above it no new retard is started. Breakpoints: engine speed (low-cam rpm code).

## In the code

5AC5: LB A,236h, VCAL 0, CMPB A,0BBh, carry to 231h.6. 0DD0: with 231h.6 set a new retard is not triggered (only the running value 237h continues); clear, a rising throttle (21Bh.1, 0BDh &gt;= 10h) starts it at 0DE3. 231h.6 also gates 5CC5. Manual gearbox only (0DA9), 5-120 km/h, coolant warm.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Tip-In Ignition Retard Throttle Limit vs Engine Speed|P28-Tip-In-Ignition-Retard-Throttle-Limit-vs-Engine-Speed]].

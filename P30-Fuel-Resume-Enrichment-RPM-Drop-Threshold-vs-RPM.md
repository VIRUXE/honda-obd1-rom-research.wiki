**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x62A3` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) |
| Units | µs per rev over 3 samples (shown = stored x 32) |
| How sure | High |

Values: word: change of crank period over three samples (0B0h, timer counts) above which extra fuel is added after a decel fuel cut. Breakpoints: engine speed (low-cam rpm code 12Dh). Values shown as stored. Shown as the change of the time of one revolution over three samples (32 us per period count).

## In the code

For 4 passes after a fuel cut ends (counter 17Dh, 1E53-1E87) 1E7C-1E7F look it up with 12Dh (VCAL 1) and 1E80 compares it with 0B0h (computed at 0789-0791); if rpm is falling (11Bh.7 clear) faster than the threshold, 1E8D-1EA2 add 250/1024 or 125/1024 of the base pulse as 142h, added to the pulse at 1F01.

## In the emulator

With its values raised by a quarter: injector time +3 % at idle again (second warm drive).

The same table in the other firmware type: [[P28 Fuel Resume Enrichment RPM Drop Threshold vs RPM|P28-Fuel-Resume-Enrichment-RPM-Drop-Threshold-vs-RPM]].

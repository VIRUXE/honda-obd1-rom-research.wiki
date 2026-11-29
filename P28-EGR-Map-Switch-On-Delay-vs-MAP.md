**obd1-p28.xdf**, category [[P28 Outputs|P28-Outputs]]. Address `0x653A` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: MAP code, kPa) |
| Units | as stored (firings) |
| How sure | Medium |

Values: delay in passes of the engine calculation, loaded into 3EEh and counted down at 0AB8 while 219h.6 keeps its old state; stock FFh at both points (VCAL 1 layout: x high, y, x low, y). Breakpoints: MAP code 235h, two points (FFh and 00h). Named from the P30 type's table at 0x641C; traced again in this ROM's code and read in the emulator (build/emu/cover-p28). Values shown as stored. Counted down at 0x0AB8, in the engine calculation (0x0A9A ran twice per revolution in the emulator).

## In the code

0A77..0AB1: only with 216h.7 (option 60F0h, 00 here). 0A7F..0A83: 223h.5 = EGR lift 29Eh above the inline threshold at 0A80 (FFh in this calibration) ; when 29Ch is non-zero (0A93) or 21Dh.6 is set, X1 = tbl\_653a and DP = 3EEh while 223h.5 is set, and on a change of 223h.5 LB A,237h (MAP) ; VCAL 1 ; STB A,[DP]. 29Eh is ADCR3H minus the closed position 2A0h (2E21..2E66). Read in the EGR set-up (cover-p28/egr.bin, with the battery stepped so the lift crosses the threshold); raising it lengthened 3EEh and moved the change of maps.

## In the emulator

With its values raised by a quarter: spark -1.0° at cruise 3 (EGR set-up drive). The code read this table only with EGR switched on and its thresholds in the code opened (an automatic).

The same table in the other firmware type: [[P30 EGR Map Switch-On Delay vs MAP|P30-EGR-Map-Switch-On-Delay-vs-MAP]].

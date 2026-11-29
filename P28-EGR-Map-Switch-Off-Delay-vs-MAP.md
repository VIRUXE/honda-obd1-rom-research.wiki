**obd1-p28.xdf**, category [[P28 Outputs|P28-Outputs]]. Address `0x653E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: MAP code, kPa) |
| Units | as stored (firings) |
| How sure | Medium |

Values: delay in passes of the engine calculation, loaded into 3EFh; stock FFh at both points (VCAL 1 layout). Breakpoints: MAP code 235h, two points (FFh and 00h). Named from the P30 type's table at 0x6420; traced again in this ROM's code and read in the emulator (build/emu/cover-p28). Values shown as stored.

## In the code

0AA3..0AA7: the same code as 653Ah; taken when 223h.5 has just cleared (JBS 223h.5 skips INC DP / MOV X1,#tbl\_653e), timer 3EFh. Read in the EGR set-up when the lift fell below the threshold; raising it lengthened 3EFh.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and EGR set-up drives. The code read this table only with EGR switched on and its thresholds in the code opened (an automatic).

The same table in the other firmware type: [[P30 EGR Map Switch-Off Delay vs MAP|P30-EGR-Map-Switch-Off-Delay-vs-MAP]].

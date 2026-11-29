**obd1-p30.xdf**, category [[P30 Outputs|P30-Outputs]]. Address `0x6420` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: MAP code, kPa) |
| Units | as stored (firings) |
| How sure | Medium |

Values: delay in passes of the engine calculation, loaded into 387h; stock FFh at both points (VCAL 2 layout). Breakpoints: MAP code 235h, two points (FFh and 00h). Values shown as stored.

## In the code

0A75..0A83: same code as 641C; selected when 226h.5 has just cleared (JBS 226h.5 skips INC DP / MOV X1,#tbl\_6420), timer 387h, during which 219h.6 stays set so the alternative maps stay in use. Same conditions and same inference as 641C.

## In the emulator

With its values raised by a quarter: injector time +13 % at cruise low v2 (EGR set-up drive) and +8 % at cruise low v (EGR set-up drive) (and in 1 more leg); spark -4.8° at cruise low v2 (EGR set-up drive) and -3.9° at cruise low v (EGR set-up drive) (and in 2 more legs). The code read this table only with EGR switched on and its thresholds in the code opened.

The same table in the other firmware type: [[P28 EGR Map Switch-Off Delay vs MAP|P28-EGR-Map-Switch-Off-Delay-vs-MAP]].

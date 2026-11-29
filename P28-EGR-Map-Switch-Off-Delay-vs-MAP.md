**obd1-p28.xdf**, category [[P28 Outputs|P28-Outputs]]. Address `0x653E` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: MAP code, kPa) |
| Units | as stored (firings) |
| How sure | Medium, carried from the P30 type |

Values: delay in passes of the engine calculation, loaded into 387h; stock FFh at both points (VCAL 2 layout). Breakpoints: MAP code 235h, two points (FFh and 00h). Carried from the table at 0x6420 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

0A75..0A83: same code as 641C; selected when 226h.5 has just cleared (JBS 226h.5 skips INC DP / MOV X1,#tbl\_6420), timer 387h, during which 219h.6 stays set so the alternative maps stay in use. Same conditions and same inference as 641C.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 EGR Map Switch-Off Delay vs MAP|P30-EGR-Map-Switch-Off-Delay-vs-MAP]].

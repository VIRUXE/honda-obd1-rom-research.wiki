**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6B8C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % per firing (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: word subtracted from the after-start air 27Ch per pass. Breakpoints: coolant temperature. Carried from the table at 0x68F8 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown on the idle valve opening's scale, taken off the after-start air on each pass of the engine calculation (0x3688).

## In the code

30D3..30E8: with run timer 0E8h &lt; 0Ch, VCAL 1 with 0C1h gives the step subtracted from 27Ch; this table is used when feedback is active (228h.5) and rpm code 236h &gt;= 292h. The placeholder input is wrong: 236h only selects the table, the breakpoints are coolant temperature (30E2).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Valve After-Start Air Decay Step (Fast)|P30-Idle-Valve-After-Start-Air-Decay-Step-(Fast)]].

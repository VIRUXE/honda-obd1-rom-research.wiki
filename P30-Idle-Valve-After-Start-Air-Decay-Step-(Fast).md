**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x68F8` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % per firing (shown = stored / 163.83) |
| How sure | High |

Values: word subtracted from the after-start air 27Ch per pass. Breakpoints: coolant temperature. Values shown as stored. Shown on the idle valve opening's scale, taken off the after-start air 27Ch on each pass of the engine calculation (0x30D3, twice per revolution).

## In the code

30D3..30E8: with run timer 0E8h &lt; 0Ch, VCAL 1 with 0C1h gives the step subtracted from 27Ch; this table is used when feedback is active (228h.5) and rpm code 236h &gt;= 292h. The placeholder input is wrong: 236h only selects the table, the breakpoints are coolant temperature (30E2).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Valve After-Start Air Decay Step (Fast)|P28-Idle-Valve-After-Start-Air-Decay-Step-(Fast)]].

**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x626B` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | V (shown = stored x 5 / 256) |
| How sure | High, carried from the P30 type |

Values: throttle position threshold, same units as throttle byte 0B9h. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x615E of the P30 type, whose code this was read from (the tables were paired by code 8, bytes 100%); the RAM addresses named are that ROM's.

## In the code

15B1 selects it while the full-throttle flag 127h.6 is clear (higher values than the exit table, so the pair is a hysteresis); VCAL 0 at 15B4, compared with 0B9h at 15B5, result to 127h.6, used at 16A9. eCtune CloseLoopParamA is the same table (read at its 1622).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Full Throttle TPS Threshold vs RPM (Enter)|P30-Full-Throttle-TPS-Threshold-vs-RPM-(Enter)]].

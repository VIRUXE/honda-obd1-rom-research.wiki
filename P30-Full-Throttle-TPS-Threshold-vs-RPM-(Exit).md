**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6152` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | V (shown = stored x 5 / 256) |
| How sure | High |

Values: throttle position threshold, same units as throttle byte 0B9h. Breakpoints: engine speed (low-cam rpm code 12Dh).

## In the code

15AB selects it while the full-throttle flag 127h.6 is set; VCAL 0 at 15B4, compared with throttle 0B9h at 15B5, result back to 127h.6. That flag forces the open-loop enrichment path at 16A9-16C9. The base ROM of eCtune has the same pair at 161C-1628 (CloseLoopParamB).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Full Throttle TPS Threshold vs RPM (Exit)|P28-Full-Throttle-TPS-Threshold-vs-RPM-(Exit)]].

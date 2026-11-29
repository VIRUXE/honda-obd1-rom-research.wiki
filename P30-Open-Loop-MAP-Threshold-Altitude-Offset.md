**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6132` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | kPa (shown = stored x 0.36105) |
| How sure | Medium |

Values: MAP code subtracted from the threshold (0 at EEh, 30h at A0h). Breakpoints: barometric sample (0A4h), 2 points, clamped.

## In the code

3FD2..3FD8 VCAL 2 on 0A4h, stored in 16Eh; 15E6 and 15FA subtract it from the rpm curves tbl\_6122 and tbl\_6136, whose result is compared with MAP 12Ch at 1605 (flag 128h.5, feeding the 16A3..16C7 choice of the open-loop fuel factor).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Open Loop MAP Threshold Altitude Offset|P28-Open-Loop-MAP-Threshold-Altitude-Offset]].

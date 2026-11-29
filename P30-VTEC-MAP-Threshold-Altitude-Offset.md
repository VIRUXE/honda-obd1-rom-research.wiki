**obd1-p30.xdf**, category [[P30 VTEC|P30-VTEC]]. Address `0x6456` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) |
| Units | kPa (shown = stored x 0.36105) |
| How sure | High |

Values: MAP code subtracted from the threshold (0 at EEh, 65h at 88h). Breakpoints: barometric sample (0A4h), 2 points, clamped.

## In the code

3FDA..3FE0 VCAL 2 on 0A4h, stored in 159h; 11EA..11F8 subtracts it from 158h (the VTEC load threshold from tbl\_643a, stored at 11A7) before the compare with MAP 12Ch that lets VTEC engage.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 VTEC MAP Threshold Altitude Offset|P28-VTEC-MAP-Threshold-Altitude-Offset]].

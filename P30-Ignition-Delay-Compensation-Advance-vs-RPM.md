**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x6A1A` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | High |

Values: ignition advance, byte / 4 deg, added after all limits: 0 up to 669 rpm, 02h at 986, 09h at 1972, 17h at 3979, 25h at 5986, 3Bh (14.75 deg) at 8976; close to a constant 0.25 ms. Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 7 points.

## In the code

0E7F..0E85: LB A,0AAh ; MOV X1,#tbl\_6a1a ; VCAL 0 ; STB A,245h; 0F9E and 0FAB add 245h to the final advance to give 246h/247h, the angles passed to the timer set-up (CAL 4e2f). CROME lists 0x6A1A for rtP30 as 'Base Ignition Table ... added ALL THE TIME'; eCtune reads its counterpart (6A7Ah, DwellRpmTable) at 0DBA of base273. 'Delay compensation' is my reading of the linear-in-rpm values. Placeholder input is right.

## In the emulator

With its values raised by a quarter: spark +2.0° at full throttle (second warm drive) and +2.0° at full throttle (and in 37 more legs); dwell -1 % at tepid idle (cold drive).

The same table in the other firmware type: [[P28 Ignition Delay Compensation Advance vs RPM|P28-Ignition-Delay-Compensation-Advance-vs-RPM]].

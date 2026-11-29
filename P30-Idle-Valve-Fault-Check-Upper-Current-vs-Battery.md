**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6B24` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + word (breakpoints: battery voltage, V) |
| Units | V at the sense input (shown = stored x 5 / 65536) |
| How sure | High |

Values: target current word (25Ah units), low byte first: FA00h and 4700h. Breakpoints: battery voltage (2 points, clamped; C2h and 3Eh). Values shown as stored.

## In the code

3C58..3C60: VCAL 3 with 0C3h; no fault if this limit is below target current 25Ah. With the lower table it bounds the window in which a stuck valve current raises 99h.3 (code 14) at 3C71; the emulator notes describe the same check.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Valve Fault Check Upper Current vs Battery|P28-Idle-Valve-Fault-Check-Upper-Current-vs-Battery]].

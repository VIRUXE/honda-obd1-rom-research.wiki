**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6B2A` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + word (breakpoints: battery voltage, V) |
| Units | V at the sense input (shown = stored x 5 / 65536) |
| How sure | High |

Values: target current word (25Ah units), low byte first: 5100h and 1900h. Breakpoints: battery voltage (2 points, clamped; E5h and 3Eh). Values shown as stored.

## In the code

3C62..3C6A: VCAL 3 with 0C3h; no fault if this limit is at or above target current 25Ah; otherwise, with timer 2BDh expired, 99h.3 (code 14) is set at 3C71.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Valve Fault Check Lower Current vs Battery|P28-Idle-Valve-Fault-Check-Lower-Current-vs-Battery]].

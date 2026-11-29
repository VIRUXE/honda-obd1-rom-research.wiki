**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6DE6` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 2 points of breakpoint byte + word (breakpoints: battery voltage, V) |
| Units | V at the sense input (shown = stored x 5 / 65536) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: target current word (25Ah units), low byte first: 5100h and 1900h. Breakpoints: battery voltage (2 points, clamped; E5h and 3Eh). Carried from the table at 0x6B2A of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

3C62..3C6A: VCAL 3 with 0C3h; no fault if this limit is at or above target current 25Ah; otherwise, with timer 2BDh expired, 99h.3 (code 14) is set at 3C71.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Valve Fault Check Lower Current vs Battery|P30-Idle-Valve-Fault-Check-Lower-Current-vs-Battery]].

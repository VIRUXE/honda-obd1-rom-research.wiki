**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x67A0` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | % per ms (shown = stored x 100 / 16383 / 0.032) |
| How sure | High |

Values: pairs (temperature byte, gain byte): valve opening per count of crank period increase 0B0h, result limited to 2000h. Breakpoints: coolant temperature. Values shown as stored. Shown in percent of the idle valve range per millisecond of rise of the revolution time: valve counts (3FFFh = 100 %) per period count of 32 us.

## In the code

2E0A/2E0F: VCAL 0 with 0C1h, multiplied by 0B0h at 2E15, clamped to 2000h and stored in 260h (2E2C), which is added to the valve command at 3044 and 2E8A.

## In the emulator

With its values raised by a quarter: idle valve duty +2.1 points at idle neutral 2 (automatic drive).

The same table in the other firmware type: [[P28 Idle Speed Drop Catch Gain vs Coolant Temperature|P28-Idle-Speed-Drop-Catch-Gain-vs-Coolant-Temperature]].

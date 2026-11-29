**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x665E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

## In the code

2B27 keeps it when 216h.3 (automatic) is set; VCAL 1 with 0C1h at 2B38 stores 276h, the base term of the valve command once the after-start phase is over (21Ah.0 set: 2EE7, 2FC2, 2E8D).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Idle Valve Base Opening vs Coolant Temp (Automatic)|P28-Idle-Valve-Base-Opening-vs-Coolant-Temp-(Automatic)]].

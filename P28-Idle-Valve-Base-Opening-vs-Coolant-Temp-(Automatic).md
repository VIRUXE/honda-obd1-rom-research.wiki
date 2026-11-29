**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6844` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x665E of the P30 type, whose code this was read from (the tables were paired by code 5, order); the RAM addresses named are that ROM's.

## In the code

2B27 keeps it when 216h.3 (automatic) is set; VCAL 1 with 0C1h at 2B38 stores 276h, the base term of the valve command once the after-start phase is over (21Ah.0 set: 2EE7, 2FC2, 2E8D).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Valve Base Opening vs Coolant Temp (Automatic)|P30-Idle-Valve-Base-Opening-vs-Coolant-Temp-(Automatic)]].

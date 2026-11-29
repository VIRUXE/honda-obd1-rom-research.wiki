**obd1-p30.xdf**, category [[P30 Idle|P30-Idle]]. Address `0x66CA` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | Medium |

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

## In the code

2B2A/2B3F: VCAL 1 with 0C1h stores 278h, the base term instead of 276h while 21Ah.0 is clear (2EDB, 2FBD). 21Ah.0 is cleared while cranking (2AFF) and set at 2B23 by road speed, 2000 rpm, an automatic out of park/neutral, a fault, or a warm engine once counter 0E9h is full; calling that phase 'after start' is my reading. Automatic by 216h.3.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 After-Start Idle Valve Base Opening vs Coolant (Automatic)|P28-After-Start-Idle-Valve-Base-Opening-vs-Coolant-(Automatic)]].

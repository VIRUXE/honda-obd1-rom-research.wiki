**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6AE2` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x686C of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 96%); the RAM addresses named are that ROM's.

## In the code

2D39: reached only for an automatic (2D12) with the park/neutral input 211h.5 clear (5CF8); VCAL 1 with 0C1h; the result, or the larger value from 6887h when warm, is stored in 264h and added to the command at 30F5.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start, with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

The same table in the other firmware type: [[P30 Idle Valve In-Gear Addition vs Coolant Temp (Automatic)|P30-Idle-Valve-In-Gear-Addition-vs-Coolant-Temp-(Automatic)]].

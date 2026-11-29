**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6AFD` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | High, carried from the P30 type |

The last entry, a period of 0, is the end mark of the list; TunerPro shows its speed as -2147483648. Values: 5 pairs of little-endian words (target period descending, value): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: idle target crank period, word 258h (rpm = 1875000 / value). Carried from the table at 0x6887 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

2D44: when coolant 0C1h is below 34h (warm), CAL 4efe interpolates the word pairs with 258h; 2D4C keeps the larger of this and the 686Ch value, stored in 264h (2D51).

## In the emulator

With its values raised by a quarter: spark +0.5° at stall test (automatic drive); idle valve duty +1.5 points at stop in gear (automatic drive) and +1.5 points at idle in gear (automatic drive) (and in 6 more legs). The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start, with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

The same table in the other firmware type: [[P30 Idle Valve In-Gear Addition vs Idle Target (Automatic)|P30-Idle-Valve-In-Gear-Addition-vs-Idle-Target-(Automatic)]].

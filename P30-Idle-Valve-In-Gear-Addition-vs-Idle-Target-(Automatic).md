**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x6887` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: as stored) |
| Units | % (shown = stored / 163.83) |
| How sure | High |

The last entry, a period of 0, is the end mark of the list; TunerPro shows its speed as -2147483648. Values: 5 pairs of little-endian words (target period descending, value): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: idle target crank period, word 258h (rpm = 1875000 / value).

## In the code

2D44: when coolant 0C1h is below 34h (warm), CAL 4efe interpolates the word pairs with 258h; 2D4C keeps the larger of this and the 686Ch value, stored in 264h (2D51).

## In the emulator

With its values raised by a quarter: idle valve duty +1.9 points at kick down (automatic drive) and +1.8 points at cruise 100 (automatic drive) (and in 6 more legs). The code read this table only with the automatic gearbox, with EGR switched on and its thresholds in the code opened, with the EGR test command forced, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Idle Valve In-Gear Addition vs Idle Target (Automatic)|P28-Idle-Valve-In-Gear-Addition-vs-Idle-Target-(Automatic)]].

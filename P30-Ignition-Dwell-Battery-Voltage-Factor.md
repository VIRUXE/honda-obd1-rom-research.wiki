**obd1-p30.xdf**, category [[P30 Ignition Corrections|P30-Ignition-Corrections]]. Address `0x69F6` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 9 points of breakpoint byte + byte (breakpoints: battery voltage, V) |
| Units | x (shown = stored / 64) |
| How sure | High |

Values: dwell multiplier byte; 8 real pairs (FF..3F), the remaining 10 pairs are padding repeating 00,D9. Breakpoints: battery voltage (0C3h). Shown as a factor, 40h = 1.00 (about 14 V).

## In the code

3EDC..3EE2 VCAL 0 on 0C3h, stored in 24Bh; 0E8F..0E9A multiplies it by the rpm dwell curve tbl\_69e6 (24Ah) and stores the dwell word 24Ch. eCtune DwellBatteryTable follows DwellRpm2Table in the same order.

## In the emulator

With its values raised by a quarter: spark +0.5° at stall test (automatic drive); dwell +25 % at cold cruise (cold drive) and +25 % at steady load (second warm drive) (and in 39 more legs).

The same table in the other firmware type: [[P28 Ignition Dwell Battery Voltage Factor|P28-Ignition-Dwell-Battery-Voltage-Factor]].

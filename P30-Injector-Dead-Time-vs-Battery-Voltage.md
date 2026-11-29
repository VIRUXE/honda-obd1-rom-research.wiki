**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x61D6` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + word (breakpoints: battery voltage, V) |
| Units | ms (shown = stored x 0.0032) |
| How sure | High |

Values: word added to the injector pulse width, timer ticks (64h at FFh, 280h at 54h and below). Breakpoints: battery voltage (0C3h).

## In the code

414C..4152 VCAL 1 on 0C3h, word stored in 13Ch; added to the computed pulse width at 140E, 1EFD and 1F9B. eCtune InjectorBatteryOffsetTable (3 bytes per entry) is the same shape. Placeholder input is right.

## In the emulator

With its values raised by a quarter: injector time +8 % at lift off (automatic drive) and +8 % at low battery (and in 41 more legs).

The same table in the other firmware type: [[P28 Injector Dead Time vs Battery Voltage|P28-Injector-Dead-Time-vs-Battery-Voltage]].

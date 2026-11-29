**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6B1F` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 5 bytes |
| Units | °C (temperature byte) |
| How sure | High |

Values: 5 coolant temperature sensor bytes, indexed by countdown timer 2BAh / 20 (index 4 first, 28h hot, down to index 0, DFh cold).

## In the code

3BA3..3BB4: with the coolant sensor fault stored (212h.5) and the engine cranking (217h.5) 2BAh (loaded with 63h at 3A42) is divided by 14h, the byte is read and written to 0C1h; when running the fixed value 3Bh is used instead (3BB8).

## In the emulator

With its values raised by a quarter: injector time +12 % at cranking 2 (coolant fault drive) and +12 % at cranking (coolant fault drive) (and in 4 more legs); idle valve duty +0.9 points at cranking 2 (coolant fault drive) and +0.8 points at cranking (coolant fault drive). The code read this table only with a coolant sensor fault.

The same table in the other firmware type: [[P28 Substitute Coolant Temperature While Cranking|P28-Substitute-Coolant-Temperature-While-Cranking]].

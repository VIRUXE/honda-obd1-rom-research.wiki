**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6DDB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 5 bytes |
| Units | °C (temperature byte) |
| How sure | High |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 5 coolant temperature sensor bytes, indexed by countdown timer 1E7h / 20 (loaded with 63h at 4161; index 4 first, 28h hot, down to index 0, DFh cold). Named from the P30 type's table at 0x6B1F; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

42BD..42F5: with the coolant sensor fault stored (212h.5) and the engine cranking (217h.5) 1E7h is divided by 14h, LCB A,tbl\_6ddb[DP] ; STB A,0D9h; when running the fixed value 3Bh is used instead (42F7). Read in the coolant-fault drive (sensor open from the key on); raising it lengthened the cranking injector time.

## In the emulator

With its values raised by a quarter: injector time +19 % at cranking 2 (coolant fault drive) and +18 % at cranking (coolant fault drive) (and in 4 more legs); idle valve duty +0.9 points at cranking 2 (coolant fault drive) and +0.8 points at cranking (coolant fault drive). The code read this table only with a coolant sensor fault.

The same table in the other firmware type: [[P30 Substitute Coolant Temperature While Cranking|P30-Substitute-Coolant-Temperature-While-Cranking]].

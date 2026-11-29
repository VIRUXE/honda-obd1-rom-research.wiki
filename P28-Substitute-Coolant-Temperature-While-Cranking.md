**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6DDB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 5 bytes |
| Units | °C (temperature byte) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 5 coolant temperature sensor bytes, indexed by countdown timer 2BAh / 20 (index 4 first, 28h hot, down to index 0, DFh cold). Carried from the table at 0x6B1F of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

3BA3..3BB4: with the coolant sensor fault stored (212h.5) and the engine cranking (217h.5) 2BAh (loaded with 63h at 3A42) is divided by 14h, the byte is read and written to 0C1h; when running the fixed value 3Bh is used instead (3BB8).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Substitute Coolant Temperature While Cranking|P30-Substitute-Coolant-Temperature-While-Cranking]].

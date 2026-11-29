**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x63B9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | ms per 4 firings (shown = stored x 0.0032) |
| How sure | Medium, carried from the P30 type |

Values: word, amount subtracted per step from the added fuel 1DEh (4Bh cold, 7Dh warm). Breakpoints: coolant temperature (0C1h). Carried from the table at 0x62B8 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Taken off the fuel added after a fuel cut each time a counter reloaded to 4 runs out, so every fourth firing; the added fuel is injector time, 3.2 us per count.

## In the code

3FB9..3FBF VCAL 1 (word result, stored at 1E0h); 1E6F..1E77 subtracts 1E0h from 1DEh every fourth pass (counter 17Eh); 1DEh is loaded at 1E8D..1EAD after a fuel cut (counter 17Dh, set from 11Ch.2) and copied to 142h. 3-byte entries: breakpoint, word.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Fuel Cut Recovery Fuel Decay Step vs Coolant|P30-Fuel-Cut-Recovery-Fuel-Decay-Step-vs-Coolant]].

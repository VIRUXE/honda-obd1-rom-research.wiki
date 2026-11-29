**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6257` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) |
| Units | ms per firing (shown = stored x 75 / 256 x 0.0032) |
| How sure | Medium |

Values: 6 triplets (coolant byte, word): decay step factor, 004Dh cold to 0100h hot; step = 4Bh x value (via CAL 50be). Breakpoints: coolant temperature. Values shown as stored. The acceleration enrichment falls by 4Bh x this / 256 injector counts per firing while it is between words 1 and 0 of Acceleration Enrichment Decay Thresholds and Rate (0x13A4); shown as that step in milliseconds of injector time.

## In the code

5B7A -&gt; 403A: LB A,0C1h, VCAL 1, stored to 1E6h; 13A4: er0 = 1E6h, A = 4Bh, CAL 50be, result subtracted from the decaying throttle-opening enrichment 13Ah (13AD-13B5) in the middle band of the thresholds from tbl\_6221; tbl\_6269 (-&gt; 1E8h, 5C05) does the same for the last band. The placeholder gives no input; it is coolant temperature.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Tip-In Fuel Decay Rate vs Coolant Temperature (Middle Band)|P28-Tip-In-Fuel-Decay-Rate-vs-Coolant-Temperature-(Middle-Band)]].

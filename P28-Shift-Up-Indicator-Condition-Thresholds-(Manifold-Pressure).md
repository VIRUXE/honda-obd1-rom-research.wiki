**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6C44` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 2 bytes |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | Medium, carried from the P30 type |

Values: 11 hysteresis pairs (release byte, set byte): 4 x manifold vacuum 0A6h (PA-MAP, set when below) -&gt; 22Dh.0-.3; 1 x MAP code 235h -&gt; 22Dh.4; 1 x throttle 0B9h -&gt; 22Dh.5; 2 x engine speed low-cam rpm code 236h -&gt; 22Dh.6-.7; 3 x road speed km/h 0B4h -&gt; 22Eh.0-.2; all FFh in stock (function unused). Carried from the table at 0x69A8 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

45EC: X1 = table, DP = 22Dh, CAL 5277 with r2 = 0A6h (inverted) x4, 574F r2 = 235h, 5755 r2 = 0B9h, 4608 r2 = 236h x2, 4610 DP = 22Eh r2 = 0B4h x3. Reached only when 227h.3 is set and 216h.3 (automatic) is clear; the flags feed the gear/speed logic 4649-47E8 that ends in MB P0.5,C. 'Shift-up indicator' is inferred from that logic (gear, speed per gear, neutral and brake switches).

## In the emulator

Changing it changed no output in the second warm drive. The code never read this table in any of the 4 configurations tried.

The same table in the other firmware type: [[P30 Shift-Up Indicator Condition Thresholds (Manifold Pressure)|P30-Shift-Up-Indicator-Condition-Thresholds-(Manifold-Pressure)]].

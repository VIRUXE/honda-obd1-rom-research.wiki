**obd1-p28.xdf**, category [[P28 Closed Loop|P28-Closed-Loop]]. Address `0x64FD` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 4 x 6 words |
| Units | % (shown = stored / 327.68) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: same layout as the manual table: two 12-word sets by 216h.0, each 6 words by input / 48 and 6 by folded remainder; step / 32768. Carried from the table at 0x63D3 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

## In the code

4122 selects it instead of 63A3 when the automatic flag 216h.3 is set; same path to 166h/168h and 1BEB..1BF5. Bytes identical to 63A3.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start, with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

The same table in the other firmware type: [[P30 Closed Loop Step by Adjustment Input (Automatic)|P30-Closed-Loop-Step-by-Adjustment-Input-(Automatic)]].

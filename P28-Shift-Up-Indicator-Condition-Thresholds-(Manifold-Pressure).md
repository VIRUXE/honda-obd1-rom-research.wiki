**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6C44` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 2 bytes |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | Medium |

Values: 11 hysteresis pairs (release byte, set byte): 4 x manifold vacuum 0BEh (barometric 0BCh minus MAP 237h, compared the other way round) -&gt; 22Dh.0-.3; 1 x MAP code 237h -&gt; 22Dh.4; 1 x throttle 0D1h -&gt; 22Dh.5; 2 x engine speed low-cam rpm code 238h -&gt; 22Dh.6-.7; 3 x road speed km/h 0CCh -&gt; 22Eh.0-.2; all FFh in stock (function unused). Named from the P30 type's table at 0x69A8; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

4F03..4F39: X1 = tbl\_6c3c, DP = 22Dh, CAL 5C40 with r2 = 0BEh (PSWL.4 set) x4, 237h, 0D1h, 238h x2, then DP = 22Eh and r2 = 0CCh x3. Reached only when 227h.3 is set (option 6102h in test mode, or 60F3h non-zero) and 216h.3 (automatic) is clear, with 2D1h zero and 218h.6 clear (4EDC..4EF7). Read in the shift-up set-up (cover-p28/shift.bin): lowering the MAP, throttle and rpm pairs moved 22Dh at full throttle; the indicator output did not change with the other thresholds left at FFh. 'Shift-up indicator' is inferred from the gear and speed logic that follows.

## In the emulator

Changing it changed no output in the second warm and shift-up indicator set-up drives. The code read this table only with the shift-up indicator switched on.

The same table in the other firmware type: [[P30 Shift-Up Indicator Condition Thresholds (Manifold Pressure)|P30-Shift-Up-Indicator-Condition-Thresholds-(Manifold-Pressure)]].

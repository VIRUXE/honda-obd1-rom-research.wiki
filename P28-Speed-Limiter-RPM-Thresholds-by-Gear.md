**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x64AB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 5 x 2 bytes |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Read at 0x4817 as the table at 0x64A9 indexed by gear index 251h x 2; gear index 0 would be its first two bytes, 0x64A9 and 0x64AA, which are the Ramp Slope word of Rev Limit Cut (High Cam). Values: 6 byte pairs indexed by the detected gear 251h (0..5): byte 0 = low-cam rpm code used while flag 234h.3 is set, byte 1 = code used while it is clear; the flag is set when the code is below the engine speed 238h. Stock 02h/01h for gear 0, FFh/FFh (never) for the rest.

## In the code

4813..4827: LB A,251h ; SLLB ; LC A,tbl\_64a9[ACC] ; CMPB ACC (or ACCH),238h ; MB 234h.3,C. Block 47DC..486C runs only with 60F2h = 0 (the JNE at 47E0 skips it) and strap bit 3C9h.7 set and no faults: with 234h.1 (speed word 0CEh against the inline FFFFh at 47F1/47F7) and 234h.2 (0D4h against [311h] + FFh) set and 234h.0 clear (0CEh against the inline FFFFh at 47E2/47E8) it sets 234h.4, which adds FFh to the ignition retard sum at 0FBF, and with 234h.3 as well it sets 12Dh.4, which cuts fuel at 1937 -&gt; 19AC. All inline thresholds are FFh in stock, so the feature is off; calling it a speed limiter rests on the 60F2h gate. In the emulator (cover-p28/sl.bin: 47E1 = 00, the 234h.0 thresholds at 47E2/47E8 set to 0000h, the rows of gears 1 to 5 set to 80h; 3C9h reads 80h) fuel was cut from 2500 rpm in the cruise, and with the rows raised by a quarter (A0h) the cut in the full-throttle pull moved from 2181 to 3184 rpm.

## In the emulator

With its values raised by a quarter: injector time +990 % at lift off (speed limiter set-up drive) and +959 % at full throttle (speed limiter set-up drive) (and in 6 more legs); spark +148.8° at tip in (speed limiter set-up drive) and +140.4° at cruise rich (speed limiter set-up drive) (and in 5 more legs); idle valve duty +2.8 points at lift off (speed limiter set-up drive); 2 more kinds of output changed. The code read this table only with the speed limiter switched on, its thresholds in the code opened and its gear rows set to 80h.

**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x64A9` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 6 x 2 bytes |
| Units | RPM (low-cam rpm code) |
| How sure | Medium |

Values: 6 byte pairs indexed by the detected gear 251h (0..5): byte 0 = low-cam rpm code used while flag 234h.3 is set, byte 1 = code used while it is clear; the flag is set when the code is below the engine speed 238h. Stock 02h/01h for gear 0, FFh/FFh (never) for the rest.

## In the code

Not in the P30 type. 4813-4827: LB A,251h ; SLLB ; LC A,tbl\_64a9[ACC] ; CMPB ACC (or ACCH),238h ; MB 234h.3,C. Block 47DC-486C runs only with 60F2h = 0 and strap bit 3C9h.7 set and no faults: with 234h.1 (speed word 0CEh against the inline FFFFh at 47F1/47F7) and 234h.2 (0D4h against [311h] + FFh) set it sets 234h.4, which adds FFh to the ignition retard sum at 0FBF, and with 234h.3 as well it sets 12Dh.4, which cuts fuel at 1937 -&gt; 19AC. All inline thresholds are FFh in stock, so the feature is off; calling it a speed limiter rests on the 60F2h gate.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

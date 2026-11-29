**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x60F2` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, FF = disabled (stock), 00 = speed limiter allowed.

## In the code

Same table as the P30 type's 600B (the align file has it as sure; the hint 600D is wrong). Same four reads as 600B: 7B5D (non-zero forces the limiter flag 216h.2 to 0 on the strap path, P30 55E0), 600E (217h.6 from the inverted bit 7 of strap 3C7h instead of 216h.2, P30 5EE7), 6049 (non-zero keeps 216h.5 at 0, P30 562C), 5238 (zero gives specification code 02h, P30 4902). New here: 47DC non-zero skips the per-gear limiter block 47E2-4863 (table 64A9h) and 5161 the strap bit 3C9h.7 in status byte 3ACh.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Speed Limiter Disabled|P30-Speed-Limiter-Disabled]].

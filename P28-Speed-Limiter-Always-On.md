**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x60EF` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock); non-zero runs the road speed limiter even when the speed limiter flag is clear.

## In the code

Not in the P30 type. 1985-198C in the fuel cut routine: JBS 11Eh.2 -&gt; 198E, else LCB A,tbl\_60ef ; JEQ 19B0 skips the limiter. 198E-19AC is the limiter of the P30 type (its 1828-1846): rpm code 133h above C8h and road speed 0CCh at or above the inline FFh (1994) sets the fuel cut PSWL.5 at 19AC. 11Eh.2 is taken to be the copy of 216h.2 (as 116h.2 is in the P30 type), the flag set from 60FDh or the strap.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Speed Limiter Always On|P30-Speed-Limiter-Always-On]].

**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x60FD` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when test mode 60FBh is non-zero; 00 (stock) clears the speed limiter flag 216h.2, FF sets it; with 60FBh = 0 the flag comes from 7BA4h, 60F2h, 7BA5h and the inverted bit 6 of strap 3CFh.

## In the code

Same table as the P30 type's 6013 (the align file paired 6013 with 6100h, which is wrong: 6100h is 6016). 5FCE-5FE7: r0 non-zero -&gt; LCB A,tbl\_60fd ; SLLB A ; MB 216h.2,C (P30 55D3-55EC). 216h.2 gives specification code 01h at 5233 and, as 11Eh.2, runs the speed limiter at 1985-19AC. The P30 name carries its own address (6013).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 4 configurations tried.

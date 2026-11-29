**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6A0C` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | % per ms (shown = stored x 100 / 16383 / 0.032) |
| How sure | High |

Values: 7 pairs (temperature byte, gain byte): valve opening per count of crank period increase 0C8h, result limited to 2000h. Stock bytes equal 69FEh. Breakpoints: coolant temperature (0D9h). Values shown as stored.

## In the code

3318..331B: JBR 21Bh.0 ; MOV X2,#6A0Ch replaces 69FEh while the A/C clutch is on (21Bh.0, set at 4C33); the catch speed [37Bh] is then also held at 53h or more (331E..3322). Same use as 69FEh at 334E. The hint (catch gain, 67A0h of the P30 type) names the right job; the P30 type has no A/C variant.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.
